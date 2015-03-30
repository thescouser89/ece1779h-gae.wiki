## Models
Currently we have two models: Stackcard and Flashcard. A Stackcard contains a set of flashcards.

### Stackcard
To create a stackcard, use this:

```java
Stackcard stack = new Stackcard();
stack.setOwner("gary");
stack.setName("ECE1779 material");
stack.save();
```

The 'owner' field is used to specify who has the rights to edit and view the flashcards in a stack. The 'name' field is used to specify the name of that stack.

### Flashcard
To create a flashcard, it first needs to belong to a stackcard. To help facilitate this, the recommended way to create a flashcard is as follows:

```java
flashcard = stack.newFlashcard();
flashcard.setQuestion("Who let the dogs out?");
flashcard.setAnswer("WHO!?");
flashcard.save();
```

To notify if the user guessed right or wrong:
```java
flashcard.incrementRights();
// or
flashcard.incrementWrongs();
```

### Helper methods
To get a list of stackcards that belong to an owner, use this:

```java
List<Stackcard> stacks = StackCard.getStacks(String owner);
```

To get a list of flashcards that belong to a particular stackcard, use this:

```java
List<Flashcard> flashcards = stack.getFlashcards();
```

To get a particular flashcard or stackcard by key:

```java
Flashcard.find(*key*);
Stackcard.find(*key*);
```

## TODO:
In the future I'm going to add `stack.getStats()` and `stack.clearStats()` methods.