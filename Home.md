Welcome to the Psychiatrist-expert-systems wiki!

This system qualifies as an expert system because it encodes domain expertise (diagnostic rules and required symptoms) in a structured knowledge base, then applies an inference mechanism (rule checking, symptom matching, and interactive questioning) to reach conclusions—akin to how a human expert would use professional guidelines to make decisions.

The reasoning occurs in functions like check_disorders_with_threshold (which evaluates how many symptoms match each rule) and gather_missing_symptoms_for_disorders (which queries users about any required symptoms still unknown). These steps collectively form the “inference engine,” applying the knowledge base’s rules to the user’s facts.

It demonstrates a backward chaining flavour because, for each potential disorder, the system checks the “if” conditions (the required symptoms) that are yet to be confirmed and asks the user about them. In other words, it begins with a hypothesis (“Could it be this disorder?”) and works backwards to verify or refute the necessary facts (symptoms). If the user denies enough required symptoms, that disorder is eliminated; if the user affirms enough, the diagnosis is finalised.

Req ID | Functional Requirement | Met?
-- | -- | --



