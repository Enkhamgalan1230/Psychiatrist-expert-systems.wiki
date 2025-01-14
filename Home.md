Welcome to the Psychiatrist-expert-systems wiki!

This system qualifies as an expert system because it encodes domain expertise (diagnostic rules and required symptoms) in a structured knowledge base, then applies an inference mechanism (rule checking, symptom matching, and interactive questioning) to reach conclusions—akin to how a human expert would use professional guidelines to make decisions.

The reasoning occurs in functions like check_disorders_with_threshold (which evaluates how many symptoms match each rule) and gather_missing_symptoms_for_disorders (which queries users about any required symptoms still unknown). These steps collectively form the “inference engine,” applying the knowledge base’s rules to the user’s facts.

It demonstrates a backward chaining flavour because, for each potential disorder, the system checks the “if” conditions (the required symptoms) that are yet to be confirmed and asks the user about them. In other words, it begins with a hypothesis (“Could it be this disorder?”) and works backwards to verify or refute the necessary facts (symptoms). If the user denies enough required symptoms, that disorder is eliminated; if the user affirms enough, the diagnosis is finalised.

And based on the finalised disorder, it chains to more advice based on user's decision. It asks question and gives advice for the user. So that, it will be another form of chaining.

All the symptoms are collected from the NHS website or trustworthy sources. Gathered document can be found [here.](https://github.com/Enkhamgalan1230/Psychiatrist-expert-systems/blob/41fa27d9629b95d9682ba0727bac92813242dfac/Symptoms.docx)

| ID  | Functional Requirement                                                   | Met |
|-----|--------------------------------------------------------------------------|-----|
| 1   | The system shall greet the user and ask how they feel.                   | ✅  |
| 2   | The system shall parse the user’s input and identify relevant symptoms.  | ✅  |
| 3   | The system shall determine which disorders reference those symptoms.     | ✅  |
| 4   | The system shall inquire about missing (unknown) symptoms as needed.     | ✅  |
| 5   | The system shall calculate how many required symptoms match per disorder.| ✅  |
| 6   | The system shall finalise a single disorder if its match ratio is ≥60%.  | ✅  |
| 7   | The system shall allow the user to narrow down multiple possible matches.| ✅  |
| 8   | The system shall display a concluding summary and disclaimer.            | ✅  |
| 9   | The system shall ask further questions based on final disorder.          | ✅  |
| 10  | The system shall display a concluding more advice on the disorder.       | ✅  |
| 11  | The system stops straight away if user says 'suicide'.                   | ✅  |

| ID  | Non-Functional Requirement                                                   | Met |
|--------|------------------------------------------------------------------------------|-----|
| 1   | The system should provide a response within two seconds for each user input. | ✅ |
| 2   | The system should handle a minimum of 10 users concurrently without performance loss. | ✅ |
| 3   | The system must ensure data privacy by storing minimal sensitive information. | ✅ |
| 4   | The system’s prompts and outputs must be presented in a clear, user-friendly format. | ✅ |
| 5   | The system should be stable and reliable over prolonged usage.               | ✅ |
| 6   | The system should be maintainable and allow for updates to the knowledge base.| ✅ |
| 7   | The system should be accessible to users via a simple text-based interface.   | ✅ |


# **Example usage:**

![Test SS1](https://github.com/Enkhamgalan1230/Psychiatrist-expert-systems/blob/f1a19d59f620ce9a1d0a9a37e72d0fa57c613dd8/Test%20Screenshot/1a.png)
![Test SS2](https://github.com/Enkhamgalan1230/Psychiatrist-expert-systems/blob/f1a19d59f620ce9a1d0a9a37e72d0fa57c613dd8/Test%20Screenshot/2a.png)
![Test SS3](https://github.com/Enkhamgalan1230/Psychiatrist-expert-systems/blob/f1a19d59f620ce9a1d0a9a37e72d0fa57c613dd8/Test%20Screenshot/3a.png)


**Team members:**

1. Enkh-Amgalan Enkhbayar 22135347
2. Crown Caeser 22038807
3. Nicole Bebb 22044097