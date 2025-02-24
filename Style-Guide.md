# Style Guide

As more code is added to the project, we need a standardized style to make the codebase cohesive. 

## General Guidelines

In general, code should be written in a way that is readable. 

## Naming

When naming variables and functions, names should be clear, readable, and intuitive. When possible, names should be short and lack redundancy. 

When naming functions, be sure to think about how the code that calls the function will look. Many names introduce redundancy that make the code more clunky. Imagine an object called `QuestionList`. There are many names you could use for a function that adds questions to the list:
```java
void addQuestion(Question q) {...}
// This isn't *bad*, 
// however it's very possible that the instance of QuestionList would be named something like "questions" or "questionList".
// this would make calls look like `questions.addQuestion()`, or even worse `questionList.addQuestion()`

void add(Question q) {...}
// This is better,
// What is being added is implied by both the name of the class, the name of the object, and the type of the function's parameter
// `questions.add()` is much cleaner
``` 

Variable names should take into consideration how often the variable is used. Variables that are used often should typically have shorter names. Variable names should *also* avoid redundancy. Imagine a `Node` class.

```java
Node parentNode; // This is *fine*, but if it's used often it could be a little clunky. The "Node" part of the name is a little redundant, as it's implied both by the type of the variable, and by the class itself, and the context of use  
Node parent; // This could be better. It's short, it's simple, and it conveys all of the information needed. If any more information is needed, it could be added as documentation instead. 

// I hesitate to say that one is *better* than the other, as it depends.
// `parentNode` has more information but is longer, while `parent` is shorter but could be less intuitive. 
// It should be determined on a case by case basis what information can be removed and what should be kept.   

```

When names are unintuitive, or they lack necessary information about the variable or function, the name should either be changed, or it should be **documented**.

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