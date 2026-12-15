# Technology Adoption Scorecard

[Run the live demo](https://precious-agbonifi-dev.github.io/technology-adoption-scorecard/) · [Source](index.html)

A fictional rollout with four selectable scenarios. Filter by team and change adoption and error thresholds to see how the recommendation changes. The decision applies only to the teams in view.

- Weekly use = active eligible users / eligible users. Each active user represents one reviewed pilot case for the illustrative quality metric; error rate = flagged cases / reviewed cases.
- Time saved is the unweighted mean of team-level baseline minus pilot medians. It is a directional team comparison, not pooled user-level time saved or a causal impact estimate.
- **Stop** if any selected team gets slower or breaches the error gate. Otherwise **fix** if any team misses the adoption threshold or shows no time benefit. **Scale cautiously** if all selected teams clear the gates. **Wait** when there is no evidence.
- Use a real pilot to check sample sizes, period effects, changes in case mix, inclusion and accessibility before acting. No real rollout, measured customer outcomes or employer data are represented.

**Check:** at the defaults, Balanced shows Scale, High use / poor outcomes shows Stop, Uneven adoption shows Fix, and No pilot data shows Wait.
