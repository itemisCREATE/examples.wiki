All you need to create an example basically is an YAKINDU SCT project. There are one or two things you should consider before attempting to publish it as an YAKIND SCT example.

1. Your example should ideally explain one specific thing (the **scope** should be clear).
  * Good: 

    > I created an example showing how to use _Deep History States_

  * Also good:

    > I created an _operation_ that adds certain features to Statecharts, e.g. the current time.

  * You can also use stuff not directly belonging to YAKINDU SCT:

    > I created a statechart and want to show how to use it with a certain platform

  * Not as good:

    > I created an insanely huge statechart and used all available features at once

2. Your statechart should be as limited in size as possible. An example should **explain**.

As you can see, these requirements are pretty loose. When you think yoour project fits them, continue to read!
# Forking the Example-Repository
You will need a GitHub-Account to do this. Navigate to [Yakindu/examples](https://github.com/Yakindu/examples). In the upper right, there's a button named "Fork". Use it.
Now you have a copy of the Example-Repository in your account, which means you can modify it as much as you want. 
Now, you need to clone your forked repository to your computer. 

Move your project (one directory) to the repository directory. The directory's name will match the project name you selected. You can rename the directory; do so to make sure it follows our naming conventions: all lowercase, words connected with underscores: `this_is_good`, `ThisIsNot`.

Basically, you are done - but we still need to make sure that other users have a chance to understand what your example does and why they should try it. Also, YAKINDU SCT needs a way to know that your directory contains an example.

Continue with [Documenting an Example](Documenting-an-Example).
