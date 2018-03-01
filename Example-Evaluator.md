An example Evaluator looks like : 
```python
import pandas as pd
class ExampleEvaluator:
  def __init__(self, answer_file_path):
    self.answer_file_path = answer_file_path

  def _evaluate(self, submission_file_path):
    submission = pd.read_csv("submission_file_path")

    """
    Do something with your submitted file to come up
    with a score and a secondary score.

    if you want to report back an error to the user,
    then you can simply do :
      `raise Exception("YOUR-CUSTOM-ERROR")`
    """
    _result_object = {
        "score": np.random.random(),
        "score_secondary" : np.random.random()
    }
    return _result_object
```

and you should be able to use it like :
```python
evaluator = ExampleEvaluator("path_to_your_answer_file")
result = evaluator._evaluate("path_to_sample_prediction_file")
print(result)
```
