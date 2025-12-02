# bse046_quiz03 (Multi-Branch Pipeline)

This repository is for implementing a Jenkins Multi-Branch Pipeline.

The `main` branch contains a **Java** project.
The `python-branch` (to be created next) will contain a **Python** project.

The Jenkinsfile in this branch is configured to:
1. Checkout the code.
2. Compile the `HelloWorld.java` file.
3. Execute the compiled Java class.