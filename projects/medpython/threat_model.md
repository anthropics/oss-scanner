# MedPython threat model

## Intended use and trust assumptions

[MedPython](https://github.com/Medial-EarlySign/medpython) supports research on
electronic medical records and production use of trained models. We assume
different permissions in each setting.

- **Research and training.** Researchers run their own Python or native code
  with the permissions of their account. We trust them to select the code,
  models and pipeline configuration. Clinical records from other systems may
  contain invalid or unexpected values.
- **Production inference.** In an [AlgoMarker deployment](https://medial-earlysign.github.io/MR_Wiki/Tutorials/07.Deployment/),
  the operator selects and installs the model and configuration. A caller may
  submit data for one or more patients. Permission to request a prediction
  grants no authority to change the deployed model or access other requests.

## Security goals

- Keep patient records and predictions confidential, including in logs,
  error messages and diagnostic output.
- Keep each prediction associated with the correct patient, prediction time
  and request. For example, if a batch contains patients A, B and C and the
  system rejects B's record, C's score must still be attributed to C.
- Keep requests independent. Data from one request must not affect the
  results of another or prevent other callers from receiving predictions.

## Severity

Use the levels in the [security policy](https://github.com/Medial-EarlySign/medpython/blob/main/SECURITY.md).
Base severity on the authority the caller already has, the number of people
affected and whether the impact persists.

- **Critical** — Loss of control of the production process, large-scale
  disclosure of patient records or widespread silent corruption of predictions.
- **High** — Unauthorized disclosure of another patient's data, silent
  reassignment of a prediction to another patient or sustained loss of a
  shared inference service.
- **Medium** — Temporary disruption affecting other users or jobs, with
  recovery and no evidence of disclosure or lasting corruption.
- **Low** — Minor disclosure of internal technical details with no patient
  data, credentials or other sensitive content exposed.

A rejected record, an inaccurate prediction or a researcher stopping their
own process is not a security issue by itself. The key question is whether
someone can affect data, results or resources beyond their authority.
