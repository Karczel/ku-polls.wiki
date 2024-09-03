![Domain Model](https://github.com/user-attachments/assets/d7813ea1-f7e7-4aae-98a1-eb233fb6c566)

### Question to Choices
Here, 
One Question object can have many Choices, <br>
Where the relationship is that Question has Choices

or

![Domain Model copy](https://github.com/user-attachments/assets/556033d9-410c-473b-a832-c803cf9fac42)

### Choices to Question
Here, 
Many Choices can have the same Question, <br>
Where the relationship is that many Choices are a response to 1 Question

We show both of them here because Django automatically creates the reverse reference for us


# Iteration 3 Domain Model
![Domain Model drawio](https://github.com/user-attachments/assets/e630f5a7-9bad-4374-9288-aa73e25a1218)

User model holds many Question info, and in each question info, record what the user had chosen for that question
example Python code:
```
def votes(choice: Choice) -> int:
        """Return the total number of votes for a choice."""
        """get all user's choices-> count occurrence in the same question id"""
        filter(Question.id=chosen, Choice.id=<given choice>)
```