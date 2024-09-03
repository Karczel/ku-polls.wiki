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
![Domain Model drawio](https://github.com/user-attachments/assets/c54e1d17-cb3d-4056-8629-8c0b13156856)

User model holds many Question info, and in each question info, record what the user had chosen for that question

example Python code:
```
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return choice.votes.votes
```

where:
```
class Choices
    def __init__(self, question: Question, votes: Votes):
        self.question = question
        self.votes = votes
```
```
class Votes(choice: Choice) -> int:
    def __init__(self, votes=0, choice: Choice):
        self.votes = votes
        self.choice = choice

    @property
    def votes(self):
        return votes
    @property
    def question(self):
        """Return question of the choice of the vote"""
        return self.choice.question
    ...
```