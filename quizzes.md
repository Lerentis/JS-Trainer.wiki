#Quiz Evaluation

<!-- toc -->

<br>

The quiz evaluation is a combination of javascript and php. We calculate the number of questions and the number of right answers in the javascript function countValue() and send them with our form submit.


```
        function countValue(){
            quiz_fields = document.getElementsByTagName('input');
            count=0;

           for(var i=0; i< quiz_fields.length; i++){
                if(quiz_fields[i].value==1)
                    count++;
           }
            document.getElementById("points").value=count;
            var test=document.getElementById("quiz").value= (quiz_fields.length-3)/4;

        }

```

In the evaluation process we first create a new pseudo two dimensional array. At the first value we have the number of the question and on the second value we have the answer given by the user. After that we calculate the sum of answers, where a 1 indicates a right answer and a -1 a wrong one. In the next step we get the percentage based value of these values and save everything in the database with the tutorialCompleted function of the [Database Class](database.md).

```
    $question=$request->variable('quiz',0);
    $max_points=$request->variable('points',0);

    $tutorial=1;

    for($i=1;$i<=$question; $i++){
        $array_name =$i;
        $answer[$i] = $request->variable('answer' . $array_name, array(0));
    }

    $sum=0;
    $percentage=0;


    for($i = 1; $i<=count($answer); $i++)
        $sum_answer[$i]=array_sum($answer[$i]);

    for($i = 1; $i<=count($sum_answer); $i++)
        $sum+=$sum_answer[$i];

    if($sum > 0)
        $percentage=round(100/$max_points*$sum);

    $db = new db();
    $db->tutorialCompleted($user->data['user_id'],$tutorial,$percentage);

```

To display the right or wrong answers we iterate over all answers and display the given ones in the corresponding color. We do this with the JavaScript function changeQuiz(). Red for a false answer and green for a right one. If a user did not provide an answer to a question, it is not displayed in the evaluation.

```
        function changeQuiz() {
            for(var question in js_array) {
                for (var answer in js_array[question]) {
                    console.log('x:' + answer);
                    document.getElementById('answer'+question+'[' + answer + ']').hidden = false;
                    if (js_array[question][answer] == -1)
                        document.getElementById('answer'+question+'[' + answer + ']').style.color = "red";
                    else if(js_array[question][answer] == 1)
                        document.getElementById('answer'+question+'[' + answer + ']').style.color = "green";
                }
            }
        }

```

