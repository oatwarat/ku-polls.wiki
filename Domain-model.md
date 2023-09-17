![domain_model](https://github.com/oatwarat/ku-polls/blob/main/static/polls/images/domain%20model.png?raw=true)

- To count the votes for each choice, we can query the Vote class. 
- This will return all the votes cast by a specific user. We can further filter and aggregate this queryset to get the user's selected choice for each question.
- By using this domain model, we can maintain a record of each user's votes per poll question and efficiently count the votes for each choice.
