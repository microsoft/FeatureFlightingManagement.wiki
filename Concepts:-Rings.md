# Rings
The new feature is gradually exposed to users. Initially, the feature is exposed to a small set of users (let's call them Power Users). Once you are satisfied with the results, you add more users to your Power Users and observe their behaviour. Hence you will have layers of user subsets, with each set being the superset of the preview set.

Rings are a predefined set of conditions used to identify the different layers of the subset of users for a feature toggle.

In attribute-based rings, the users are chosen based on attributes like Location, Subscriptions, etc. We can choose other attributes in an enterprise application such as Division, Job Title, Specialization, etc. If we take Location as an example a sample ring distribution would be India -> Asia -> Asia + USA -> Asia + USA + Europe -> Global Rollout. So you expose the feature to all users in India, followed by users in Asia and so on.

![Rings Concept](https://github.com/microsoft/FeatureFlightingManagement/blob/main/assets/static/images/Ring%20concept.PNG)