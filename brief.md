# Dependinator — Milestone 3 brief

## Product value case

A team wants to update ajv, a JavaScript package its service uses. It has a test plan, but it has no security scan for the new version. Dependinator says **defer, Medium risk** and asks for a scan. Give it a clear scan and the answer changes to **proceed, Low risk**. Give it a scan with an issue rated 8 out of 10 and it says **defer, High risk**. The package versions are real. The team and its scans are simulated.

David Taylor is a senior developer at OCLC. He reviewed the project in a personal capacity. At Milestone 2, he wanted public package records and more time to review examples. In response, I added public release records from Maven Central for Java packages and npm for JavaScript packages. The new guide leads with an upgrade decision and shows the evidence behind it.

In the final review, David said the new documentation helped him get from a problem to an answer quickly. He rated the usefulness of the outputs 5 out of 5. But he also pointed out a risk the app can miss. A general-purpose package can affect security if another package uses it to check who has access. Dependinator assesses one upgrade at a time. David wants to see what it recommends when a team considers all the packages in one application.

## Engineering credibility checks

The app uses a trained model to estimate downtime and rollout time. It then applies decision rules to the estimates, the scan, and the service review. For example, a reviewer might find that an update stops the service from logging administrator access. A connected AI assistant explains the results. The engineer decides whether to proceed.

We tested the estimates against outcomes for 32 simulated upgrades. Dependinator came closer on 22 cases. An independent assistant came closer on 3, and they tied on 7. One miss was a webpack upgrade. The simulated service went down for 14.4 minutes. Dependinator expected little or no downtime, and the assistant gave a closer estimate. The trial tested how closely the scores matched simulated outcomes. Whether engineers can rely on the final upgrade advice in practice remains open.

David could not provide internal upgrade records for this project. His supervisor may be able to share records after seeing a working proof of concept. That is why David’s suggestion to revisit a past upgrade mattered. Testing a past decision may seem like an obvious next step, but it gives his supervisor a concrete demonstration to consider. We can show what the app would do with the facts engineers had at the time. With the team’s records, we could then compare its advice with the decision engineers made and what happened afterward.

I made no changes to the product after the final review. Dependinator is complete for this class, but I will carry out the next steps after the course ends. I have already scheduled a follow-up meeting to demonstrate the tool and seek more reliable data for that comparison.
