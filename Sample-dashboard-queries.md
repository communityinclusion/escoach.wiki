* Number of Hrs/Day = (Number of responses to a specific question / Total number of responses) x 8.
* Number of Hrs/Week = (Number of responses to a specific question / Total number of responses) x 40.

## Example 1: Looking at real data for Question ID 482 ("Where?")

* Number of responses to a specific question = `SELECT count(*) FROM surveycampaign_results WHERE answer482 IS NOT NULL AND surveyid=5420562;` = 463
* Total number of responses = `SELECT count(*) FROM surveycampaign_results WHERE surveyid=5420562;` = 465
* Number of Hrs/Day = 463/465*8 = 7.97
* Number of Hrs/Week = 463/465*40 = 39.83

## Example 2: Looking at real data for Question ID 481/590 ("Who?/Who else?")

_Results for the "Who?/Who else?" question should **always** combine responses from Question ID 481 ("Who") **and** 590 ("Who else?")._

* Number of responses to a specific question = `SELECT count(*) FROM surveycampaign_results WHERE (answer481 IS NOT NULL OR answer590 IS NOT NULL) AND surveyid=5420562;` = 300
* Total number of responses = `SELECT count(*) FROM surveycampaign_results WHERE surveyid=5420562;` = 465
* Number of Hrs/Day = 300/465*8 = 5.16
* Number of Hrs/Week = 300/465*40 = 25.81