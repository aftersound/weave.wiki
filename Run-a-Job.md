This wiki documents how things are involved in a job run.

To run a job in Weave, a few things are involved.
- Batch Framework runtime
- Batch Extensions
- A Batch App Config
- A Job Spec

Below tries to explain their relationships.

- while one Weave instance has one and only one instance of Service Framework runtime, same Weave instance might have several Batch Framework runtime(s) or have 0, at any given time. Batch Framework runtime is short-lived, always associated with a job run, it starts just before job starts and ends right after job ends. A job runs on a on-command basis, so is Batch Frame work runtime.
- one Weave instance can have several batch app configs.
- one Batch App Config can be referenced by as many as job runs.
- one Weave instance can have as many Job Spec(s) as possible.
- a command to run a job must provide a Batch App Config and a Job Spec. Specified Batch App Config is used to initialize a Batch Framework runtime with desired extensions for expected job, specified Job Spec gives instructions to Batch Framework runtime to interact with different batch extensions to fulfill the job.