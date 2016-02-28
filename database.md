# Database

<!-- toc -->

<br>

In the state of development we had to write our own database class, as the DAL (Database Abstraction Layer) of phpBB3.1 was not documented and kind of buggy. We will revert this maybe in the future to keep the DRY-Principle (Don't Repeat Yourself) in mind. This class can be found in

* [GIT ROOT]/php/include

```
<?php

include_once 'psl-conf.php';

class db{

    private $conn;

    function __construct()
    {
        $this->conn = new mysqli(HOST, USER, PASSWORD, DATABASE);
    }

    function __destruct()
    {
        $this->conn->close();
    }

    function getTotalProgress($user_id){

        $sql = "SELECT tutorial_finished
                  from user_progress
                  WHERE user_id=?;" ;

        $stmt = $this->conn->prepare($sql);

        $stmt->bind_param('i', $user_id);

        $stmt->execute();

        $result = $stmt->get_result();

        $row = $result->fetch_all();

        $progress = 0;

        for($i=0; $i <= count($row[0]) ;$i++){

            $progress+=$row[$i][0];
        }

        return $progress;

    }

    function getMaxLessons(){
        return MAX_LESSONS;
    }

    function tutorialCompleted($user_id, $tutorial_id, $correct_answers){
        $sql = "SELECT user_id
                  from user_progress
                  WHERE user_id=? AND tutorial_id=?;" ;


        $stmt = $this->conn->prepare($sql);

        $stmt->bind_param('ii', $user_id, $tutorial_id);

        $stmt->execute();

        $result = $stmt->get_result();

        $row = $result->fetch_assoc();

        if($row != NULL){

            if($correct_answers === 100){
                $sql = "UPDATE user_progress
                  SET tutorial_finished=TRUE, progress=?
                  WHERE user_id=? AND tutorial_id=?;" ;

                $stmt = $this->conn->prepare($sql);

                $stmt->bind_param('iii', $correct_answers, $user_id, $tutorial_id);

                return $stmt->execute();
            }

            $sql = "UPDATE user_progress
                  SET progress=?
                  WHERE user_id=? AND tutorial_id=?;" ;

            $stmt = $this->conn->prepare($sql);

            $stmt->bind_param('iii', $correct_answers, $user_id, $tutorial_id);

            return $stmt->execute();

        } else {
            if($correct_answers === 100){
                $sql = "INSERT INTO user_progress
                  (user_id, tutorial_id, progress, tutorial_finished)
                  VALUES (?,?,?,TRUE);" ;

                //update user_progress set tutorial_finished = true;


                $stmt = $this->conn->prepare($sql);

                $stmt->bind_param('iii', $user_id, $tutorial_id, $correct_answers);

                return $stmt->execute();
            }

            $sql = "INSERT INTO user_progress
                  (user_id, tutorial_id, progress)
                  VALUES (?,?,?);" ;


            $stmt = $this->conn->prepare($sql);

            $stmt->bind_param('iii', $user_id, $tutorial_id, $correct_answers);

            return $stmt->execute();

        }

    }

    function getProgress($user_id, $tutorial_id){

        $sql = "SELECT progress
                  from user_progress
                  WHERE user_id=? AND tutorial_id=?;" ;

        $stmt = $this->conn->prepare($sql);

        $stmt->bind_param('ii', $user_id, $tutorial_id);

        $stmt->execute();

        $result = $stmt->get_result();

        $row = $result->fetch_assoc();

        if($row['progress'] == NULL){
            return 0;
        }

        return $row['progress'];
    }

}

?>
```

As you can see we work with the mysqli driver here as well as with prepared statements, so that even if someone tries to break into our database he will not have an easy game with sql-injections.
The credentials for the Database connection can be found and changed in

* [GIT ROOT]/php/include/thepsl-conf.php 

