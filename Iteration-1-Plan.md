# Goal
To create a voting website that allows people to vote and records votes

# Milestone
- Can add questions
- Can add choices
- Can vote in shell
- Can access poll website as an admin
- Can vote on the website
- Can see the results page after voted
- The results page's results changed after voted

# Features
- Django Admin management : allows adding questions on Django UI
- Voting page
- Voting results page

# Acceptance Criteria
Test run by cloning the repository, set up and 
```python3 manage.py migrate```

```python3 loaddata data/polls-v1.json```

```python3 manage.py runserver``
and go to `http://localhost:8000` and add `/polls/` to start navigating and vote