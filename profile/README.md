![Magdala Labs. Observe. Question. Verify.](https://raw.githubusercontent.com/Magda-la/.github/main/profile/inclination.png)

# Magdala Labs

*Observe. Question. Verify.*

**An independent intelligence laboratory.** We study how small models, ordinary software and parallel computation can work together to answer questions reliably.

[Lab website](https://magda.la/) · [Code and research](https://magda-la.github.io/) · [Contact](https://magda.la/#contact)

When someone asks for next month’s orders, a model can interpret the question. A forecasting method can compare its past errors with a simple baseline. And if a month is missing, the most useful answer may be a request for the missing figure.

## Our founding projects

| Project | What it does | Try it |
| :--- | :--- | :--- |
| [TokenFoundry](https://github.com/Magda-la/tokenfoundry) | Routes a request to a calculation, a forecast or a local model through one API. | [Forecast orders without a GPU](https://github.com/Magda-la/examples#forecast-monthly-orders) |
| [Flashpoint](https://github.com/Magda-la/flashpoint) | Runs independent jobs across workers and records the result of each job. | [Run a WebAssembly job and retrieve its receipt](https://github.com/Magda-la/examples#verify-a-saved-result) |

Both projects run independently. We are testing when distributing work is worth the extra time it takes to schedule and check it.

## Current research: checking evidence

If a team reports a test as complete and later withdraws the result, which record should an assistant cite? We study how to trace a claim to its original source, recognise corrections and flag unresolved questions for review. Two answers from the same model are not independent confirmation.

## How we work

We start with a simple baseline. We count wrong answers, clarifications and abstentions separately. We measure the time and cost of getting a verified result, including failed attempts.

[Research protocols](https://github.com/Magda-la/research) · [Run the checks](https://github.com/Magda-la/benchmarks) · [Developer examples](https://github.com/Magda-la/examples)
