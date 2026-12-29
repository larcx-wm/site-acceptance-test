# Turn a site's rules into tests

**Draft, written 28 December 2026. Nothing has been run.** The pass marks below are a first suggestion. Settle them, write "Frozen" with the time here, and only then look at any test result.

Status: Not started

## The question
Do tests written from one site's safety rules catch world model mistakes that replaying ordinary runs from that site would miss?

**Example.** A lab manual says never add water to a certain acid. Does the model predict a splash, or a calm pour?

## Before any code
1. Ask five teams that already judge robot programs with a world model: who signs off on the simulator, and has a customer ever asked for outside proof?
2. Read ICAT (https://arxiv.org/abs/2604.16405). It already turns safety guidance and accident reports into 909 test cases, so check what is left to do.

## The test
1. One robot setup with paired real runs, and one open world model that accepts robot commands.
2. Write about 20 situations from that setup's own rules. Only stage ones that are safe to stage.
3. Record what really happens in each.

What gets compared:
- **Replay** of held-back ordinary runs.
- **Rule-based situations.**

Same number of runs for both.

## Pass marks (draft)
1. **Finds something new.** The rule-based situations show errors that replay missed.
2. **Means something.** Passing them predicts real outcomes.

"Beats" means the 95% interval of the difference stays above zero, resampling whole situations, not single attempts. Any miss is reported as a miss.

## It's wrong if
The rule-based situations show nothing that replay missed, or passing them doesn't predict real outcomes.

## Where it can run
No. Needs a real robot setup with staged situations. This is an estimate, not measured.

## Not checked yet
- Whether ICAT's code can run on someone else's documents.

## Changes after this was written
None yet. Log each one with the time and the reason.
