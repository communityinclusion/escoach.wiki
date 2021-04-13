Number of Hrs/Day = (Number of responses to a specific question / Total number of responses) x 8.

Number of Hrs/Week = (Number of responses to a specific question / Total number of responses) x 40.

Looking at real data for Question ID 482:

Number of responses to a specific question = `SELECT count(*) FROM surveycampaign_results WHERE answer482 IS NOT NULL AND surveyid=5420562;` = 463

Total number of responses = `SELECT count(*) FROM surveycampaign_results WHERE surveyid=5420562;` = 465

Number of Hrs/Day = 463/465*8 = 7.97

Number of Hrs/Week = 463/465*40 = 39.83