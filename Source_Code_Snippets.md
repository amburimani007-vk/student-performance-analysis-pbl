# Source code excerpts

These excerpts come from the implemented Flask application. They reference other project modules and are supplied for review.

## Separate pass checks

Source path: `services/evaluation.py`.

```python

"""Teacher-supplied pass criteria; independent internal and external minima."""
from services.common import setting

DEFAULT_PASS_RULES = {'internal_min': 24.0, 'external_min': 16.0}


def pass_rules():
    return setting('pass_rules', DEFAULT_PASS_RULES)


def uses_60_40(internal_max, external_max):
    return abs(internal_max - 60) < 1e-6 and abs(external_max - 40) < 1e-6


def evaluate_result(internal, external, internal_max=60, external_max=40):
    if internal is None or external is None or not uses_60_40(internal_max, external_max):
        return None
    rules = pass_rules()
    return internal >= rules['internal_min'] and external >= rules['external_min']

```

## Assessment presets and scaling

Source path: `services/assessment.py`.

```python

"""User-supplied evaluation scheme: 60 internal + 40 external."""
from models import db, AssessmentComponent, StudentMark
from services.common import COMPONENTS

PRESETS = {
    'regular_assignment': {'Mid 1': (45, 15), 'Mid 2': (45, 15), 'Lab': (10, 10), 'Assignment': (10, 10), 'Attendance': (10, 10), 'Semester': (100, 40)},
    'regular_project': {'Mid 1': (45, 15), 'Mid 2': (45, 15), 'Lab': (10, 10), 'Project': (10, 10), 'Attendance': (10, 10), 'Semester': (100, 40)},
    'maths': {'Mid 1': (45, 15), 'Mid 2': (45, 15), 'Tutorials': (30, 30), 'Semester': (100, 40)},
}

def default_preset(subject):
    return 'maths' if (subject.code or '').startswith('MATL') or 'mathematical' in subject.name.lower() else 'regular_assignment'

def apply_preset(subject, name=None):
    name = name or default_preset(subject)
    if name not in PRESETS:
        raise ValueError('Choose a valid evaluation scheme.')
    if StudentMark.query.filter_by(subject_id=subject.id).first():
        raise ValueError('Existing marks lock the evaluation scheme. Use a new curriculum version to change rules.')
    rules = PRESETS[name]
    existing = {c.name:c for c in subject.components}
    for component_name in COMPONENTS:
        c = existing.get(component_name)
        if c is None:
            c = AssessmentComponent(subject_id=subject.id, name=component_name)
            db.session.add(c)
        c.enabled = component_name in rules
        c.maximum, c.weight = rules.get(component_name, (None, 0))
    subject.maximum_marks = 100
    subject.configured = True
    # Separate 60/40 pass thresholds are configured in Settings (services.evaluation).
    return name

```

## Bulk marks and audit history

Source path: `routes/marks.py`.

```python

from flask import Blueprint, render_template, request, redirect, url_for, flash, abort
from flask_login import login_required, current_user
from models import db, Subject, StudentMark, AuditLog
from services.common import filters, cohort_students, audit, number, setting

marks = Blueprint('marks', __name__, url_prefix='/marks')

@marks.route('', methods=['GET', 'POST'])
@login_required
def entry():
    f = filters()
    available = Subject.query.filter_by(semester_id=f['semester_id'], curriculum_version=setting('curriculum_version'), archived=False).order_by(Subject.name).all()
    sid = request.values.get('subject_id', type=int)
    subject = db.get_or_404(Subject, sid) if sid else None
    if subject and subject not in available:
        abort(400, 'Subject does not match the selected semester/curriculum.')
    students = cohort_students(f)
    components = [c for c in subject.components if c.enabled] if subject else []
    existing = StudentMark.query.filter_by(subject_id=sid, academic_year_id=f['academic_year_id'], semester_id=f['semester_id'], period=f['period']).all() if subject else []
    lookup = {(m.student_id, m.component_id): m for m in existing}
    if request.method == 'POST':
        if not subject or not subject.configured or not components:
            raise ValueError('Select a subject with a configured assessment.')
        changed = 0
        for student in students:
            for c in components:
                key = f'm_{student.id}_{c.id}'
                if key not in request.form:
                    continue
                value = number(request.form[key], f'{student.name} · {c.name}', 0, c.maximum)
                mark = lookup.get((student.id, c.id))
                expected = number(request.form.get(f'v_{student.id}_{c.id}'), 'Record version', 0, required=True, integer=True)
                if (mark.version if mark else 0) != expected:
                    abort(409, 'Marks changed since this page was loaded. Reload and review the latest values before saving.')
                old = mark.value if mark else None
                if old == value:
                    continue
                change_context = {'student_id': student.id, 'subject_id': subject.id, 'component': c.name, 'academic_year_id': f['academic_year_id'], 'semester_id': f['semester_id'], 'period': f['period']}
                if value is None:
                    audit('delete', 'mark', mark.id, before={**change_context, 'value': old}, after={**change_context, 'value': None})
                    db.session.delete(mark)
                else:
                    if mark is None:
                        mark = StudentMark(student_id=student.id, subject_id=subject.id, academic_year_id=f['academic_year_id'], semester_id=f['semester_id'], component_id=c.id, period=f['period'], teacher_id=current_user.id, value=value)
                        db.session.add(mark)
                    else:
                        mark.value, mark.teacher_id = value, current_user.id
                    db.session.flush()
                    audit('create' if old is None else 'update', 'mark', mark.id, before={**change_context, 'value': old}, after={**change_context, 'value': value})
                changed += 1
        db.session.commit()
        flash(f'Saved {changed} mark changes. Empty cells remain Not Entered.', 'success')
        return redirect(url_for('marks.entry', **f, subject_id=subject.id))
    return render_template('marks.html', title='Marks entry', f=f, subjects=available, subject=subject, students=students, components=components, lookup=lookup)

@marks.get('/history')
@login_required
def history():
    page = max(1, request.args.get('page', 1, type=int))
    rows = AuditLog.query.filter_by(entity='mark').order_by(AuditLog.created_at.desc(), AuditLog.id.desc()).paginate(page=page, per_page=50, error_out=False)
    return render_template('history.html', title='Marks modification history', pagination=rows)

```

## Exam readiness estimate

Source path: `services/readiness.py`.

```python

"""Explainable pre-exam scenarios, not a trained or calibrated probability model.

Current-semester final-exam scores are NEVER inputs. Only current internal data,
earlier-semester final scores, attendance, homework and study hours are used.
"""
from models import db, Semester, Enrollment
from services.analytics import student_performance, mean
from services.attendance_data import study_profile, is_demo
from services.evaluation import pass_rules, uses_60_40
from services.guidance import subject_guidance

FACTOR_WEIGHTS = [('Mid 2', .35), ('Mid 1', .25), ('Previous semester exams', .20),
                  ('Attendance', .10), ('Homework completion', .05), ('Study routine', .05)]


def exam_readiness(student, f, performance=None):
    p = performance or student_performance(student, f, history=False)
    semester = db.session.get(Semester, f['semester_id'])
    earlier = Enrollment.query.join(Semester).filter(Enrollment.student_id == student.id,
                                                   Semester.number < semester.number).all()
    history, past_exams = [], []
    for enrollment in sorted(earlier, key=lambda e: (e.semester.number, e.academic_year.name)):
        hf = dict(academic_year_id=enrollment.academic_year_id, semester_id=enrollment.semester_id,
                  section_id=enrollment.section_id, period=f['period'])
        hp = student_performance(student, hf, history=False)
        # Only subjects with complete results count as completed historical exams.
        exams = [r['components'].get('Semester', {}).get('percentage') for r in hp['subjects'] if r['percentage'] is not None]
        past_exams.extend(exams)
        history.append({'label': f'{enrollment.academic_year.name} · Year {enrollment.semester.year} / Semester {enrollment.semester.number}',
                        'filters': hf, 'average': hp['average'], 'attendance': hp['attendance']['percentage'],
                        'passed': hp['passed_subjects'], 'failed': hp['failed_subjects'], 'pending': hp['pending_results']})
    prior_exam = mean(past_exams)
    study = study_profile(student, f)
    study_hours = study.study_hours if study else None
    homework = study.homework_rate if study else None
    rules = pass_rules()
    rows, common_suggestions = [], []
    attendance = p['attendance']['percentage']
    if attendance is not None and attendance < 75:
        # Exact additional consecutive present days to reach 75%.
        import math
        days = math.ceil(max(0, (.75 * p['attendance']['total'] - p['attendance']['attended']) / .25))
        common_suggestions.append(f'Attendance is {attendance:.1f}%. Attend the next {days} recorded working days to reach 75%, if all are present. Confirm the actual calendar with the teacher.')
    if homework is not None and homework < 70:
        common_suggestions.append(f'Homework completion is {homework:g}%. Set a weekly target of at least 80% and review missed work with the teacher.')
    if study_hours is not None and study_hours < 2:
        common_suggestions.append(f'Current study time is {study_hours:g} hours/day. Plan two focused one-hour sessions and review progress weekly.')
    for r in p['subjects']:
        components = r['components']
        values = {'Mid 2': components.get('Mid 2', {}).get('percentage'),
                  'Mid 1': components.get('Mid 1', {}).get('percentage'),
                  'Previous semester exams': prior_exam, 'Attendance': attendance,
                  'Homework completion': homework,
                  'Study routine': min(100, study_hours / 3 * 100) if study_hours is not None else None}
        factors = [{'name': name, 'value': values[name], 'weight': weight * 100} for name, weight in FACTOR_WEIGHTS]
        weight = sum(w for name, w in FACTOR_WEIGHTS if values[name] is not None)
        has_mid = values['Mid 1'] is not None or values['Mid 2'] is not None
        estimate = round(sum(values[name] * w for name, w in FACTOR_WEIGHTS if values[name] is not None) / weight, 1) if has_mid and weight else None
        external = round(estimate * .4, 2) if estimate is not None else None
        lower = round(max(0, estimate - 10) * .4, 2) if estimate is not None else None
        upper = round(min(100, estimate + 10) * .4, 2) if estimate is not None else None
        internal = r['internal_marks']
        scheme_valid = uses_60_40(r['internal_max'], r['external_max']) and r['subject'].configured
        internal_ok = internal >= rules['internal_min'] if internal is not None and scheme_valid else None
        if not scheme_valid:
            status, reason = 'Insufficient data', 'This estimate requires a configured 60 internal / 40 external scheme.'
        elif internal_ok is False:
            status, reason = 'Internal requirement not met', f'Internal {internal:g}/60 is below {rules["internal_min"]:g}/60. An exam score alone cannot meet both pass requirements.'
        elif internal is None or estimate is None:
            status, reason = 'Insufficient data', 'Enter every enabled internal component and at least one mid examination before estimating the result.'
        elif external < rules['external_min']:
            status, reason = 'Needs improvement', f'Estimated exam score {external:g}/40 is below {rules["external_min"]:g}/40.'
        elif lower < rules['external_min']:
            status, reason = 'Borderline', 'The point estimate meets both requirements, but a 10-point lower raw exam scenario falls below the exam minimum.'
        else:
            status, reason = 'Likely pass', 'Internal marks meet the requirement and the estimated exam score has a margin above the minimum.'
        if not scheme_valid:
            estimate = external = lower = upper = None
        guidance = subject_guidance(components, configured=scheme_valid, internal=internal,
                                    internal_min=rules['internal_min'], pre_exam=True, status=status,
                                    exam_target=min(100, rules['external_min'] / .4 + 10))
        rows.append({'subject': r['subject'], 'internal': internal, 'internal_ok': internal_ok,
                     'exam_raw': estimate, 'exam_scaled': external, 'lower_scaled': lower, 'upper_scaled': upper,
                     'projected_total': round(internal + external, 2) if internal is not None and external is not None else None,
                     'exam_required_raw': rules['external_min'] / .4, 'status': status, 'reason': reason,
                     'factors': factors, 'coverage': round(weight * 100), 'suggestions': [guidance], 'guidance': guidance})
    counts = {name: sum(r['status'] == name for r in rows) for name in ['Likely pass', 'Borderline', 'Needs improvement', 'Internal requirement not met', 'Insufficient data']}
    if not rows or counts['Insufficient data'] == len(rows):
        overall = 'Insufficient data'
    elif counts['Internal requirement not met']:
        overall = 'Internal requirement not met'
    elif counts['Needs improvement']:
        overall = 'Needs improvement'
    elif counts['Insufficient data']:
        overall = 'Insufficient data'
    elif counts['Borderline']:
        overall = 'Borderline'
    else:
        overall = 'Likely pass'
    if not common_suggestions:
        common_suggestions.append('Maintain regular study, complete assignments, and use a timed mock exam to check readiness.')
    return {'student': student, 'subjects': rows, 'status': overall, 'counts': counts, 'rules': rules,
            'internal_average': p['internal_marks_average'], 'exam_average': mean([r['exam_scaled'] for r in rows]),
            'mid1': p['component_means']['Mid 1'], 'mid2': p['component_means']['Mid 2'],
            'attendance': attendance, 'study': study, 'history': history, 'prior_exam': prior_exam,
            'suggestions': common_suggestions, 'synthetic': is_demo(f)}

```
