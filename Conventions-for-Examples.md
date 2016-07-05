# Conventions for Examples
You want to create and submit your own example? Great! While doing so, please stick to the following conventions:

## Directory
Each example must reside in a directory of its own within the repository's root directory. Please choose a descriptive directory name! It **must** be all lower case with an underscore as word separator.
* Example: ``coffee_machine``

## Description
An example should have a description. The documentation **must** be in HTML, and it **must** be in a file named ``index.html`` on the top level of your example directory.
* Example: ``coffee_machine/index.html``

Please use the following HTML code as a template for your ``index.html`` file and modify it as needed:
```
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>The Example's Title Goes Here</title>
<link href="../css/style.css" rel="stylesheet">
</head>
<body class="body-container">
  <h1>The Example's Title Goes Here</h1>
  <p>The example's description goes here. Use HTML elements as you see fit.
    You can use images like this one:</p>
  <p><img class="standard-image" alt="The state machine" src="images/the_state_machine.png"/></p>
</body>
```
