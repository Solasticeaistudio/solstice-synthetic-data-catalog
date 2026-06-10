# Dataset Card: Behavioral Health Operations

## Summary

A synthetic behavioral health quality and patient-flow dataset concept for
analytics, dashboarding, workflow testing, and model validation without PHI
exposure.

The pack simulates referral intake, admissions, safety events, de-escalation,
discharge planning, step-down transitions, and follow-up outcomes across a
multi-site behavioral health operating model.

## Intended Users

- behavioral health operators
- digital health vendors
- quality and safety teams
- analytics and BI teams
- workflow software builders

## Example Tables

- facilities
- programs
- patients_synthetic
- referrals
- episodes_of_care
- assessments
- safety_events
- de_escalation_interventions
- restraint_seclusion_events
- medication_management
- discharge_plans
- follow_up_events
- bed_capacity_census
- staffing_shifts
- payer_authorization
- quality_metrics_daily

## Example Questions

- Which referral sources convert best into inpatient, PHP, or IOP care?
- How do authorization delays affect time to admit?
- Where do safety events cluster by acuity, staffing, and program type?
- Which de-escalation approaches most often avoid restraint or seclusion?
- Which discharge-planning elements correlate with seven-day follow-up?

## Public Release Position

Card only. Healthcare-like datasets deserve conservative release handling even
when synthetic. A public pack should ship only after PHI-risk review,
documentation, and sample-size limits are applied.
