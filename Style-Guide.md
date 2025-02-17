# Style Guide

As more code is added to the project, we need a standardized style to make the codebase cohesive. 

## General Guidelines

In general, code should be written in a way that is readable. 

## Bracket Placement

Typically, brackets should follow the [Allman Style](https://en.wikipedia.org/wiki/Indentation_style#Allman_style)

```java
while (x == y)
{
	...
}
```

Exceptions to this can be made for lambda functions like this

```java
button.addActionListener((ActionEvent e) -> {
    ...
});
```

Exceptions can also be made for try-catch statements, if you feel that the Allman style is too bulky. 

## Indentation

All code should be indented using **tabs**. You should be able to configure your IDE to use tabs instead of spaces. 

## Spacing

When writing code, be sure to give it room to breathe. Blank lines can be used to organize your code and make it more readable. Comments **do not count** as blank lines. 

Spaces should also be placed between operators and the variables they affect in most cases.

Bad code:
```java
beepBoop();
// check the thing
if (x==y)
{
	foo();
	// This does bar
	bar();
	doThing();
	return;
}
dingDong();
```

Good Code:
```java
beepBoop();

// check the thing
if (x == y)
{
	foo();
	bar(); // This does bar

	doThing();
	
	return;
}

dingDong();
```

Small comments on single small lines can sometimes be placed after the statement itself.

Code that performs a single action should be grouped together. A good example of this is Emily's layout code.

```java
questionConstraint.fill = GridBagConstraints.HORIZONTAL;
questionConstraint.gridx = 0;
questionConstraint.gridy = 0;
```

Here, the `questionConstraint` object is being configured, so grouping it together makes sense. 

Optionally, the developer could also place a line between setting the `fill` and setting the `gridx` and `gridy`, as `gridx` and `gridy` are more related to each other than `fill`. 

An example of this can be seen in this constructor code

```java
this.id = id;

this.title = title;
this.label = Label.text(title);

this.type = type;
this.points = points;
```

Here, as `title` and `label` are somewhat similar, they are grouped together. `type` and `points` are very different in terms of contents, but both are similar to metadata, so they are grouped together. Meanwhile, `id` is in a group of its own. 

Another example is this code here

```java
this.answers.clear();
this.correctAnswers.clear();

fireEvent(new QuestionUpdateEvent(this));
```

Here, clearing the answers and clearing the correct answers could be considered one cohesive action. Meanwhile, firing the event doesn't fit into that action, therefore it is slightly separated from the other two statements. 

## Lambda Functions and Anonymous Classes

When applicable, lambda functions should be used over anonymous classes. They're smaller and easier to read.

If anonymous classes become excessively large, they should be converted into regular classes if possible.  

## Documentation

Documentation should be applied to any function that is intended to be used by another person.

Documentation should also be applied to anything that might be confusing to someone reading or using your code. For example, if your code doesn't work under specific edge cases, it should be documented. 

In some cases, documentation *can* be omitted. If a function is simple enough where documentation becomes redundant, documentation becomes optional, but recommended. 