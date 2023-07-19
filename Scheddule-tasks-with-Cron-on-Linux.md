1 cron par utilisateur sur Linux  
on ouvre : `crontab -e`  
on édite les taches avec les heures de départ associées [help1](https://crontab.guru/#0_22_*_*_1-5)
exemple :  
`# ajout de 3 cron : 9h, 14h et 19h du lundi au vendredi`  
`# 0 9 * * 1-5 /home/instrumentation/start.sh`  
`# 0 14 * * 1-5 /home/instrumentation/start.sh`  
`# 0 19 * * 1-5 /home/instrumentation/start.sh`  
ou  
`# 0,20,40 0-20/4 * 4 *` “At minute 0, 20, 40 past every 4th hour from 20 through 4 in april.”   
`# 0 0,12 1 */2 *`  “At minute 0 past hour 0 and 12 on day-of-month 1 in every 2nd month.”  

Il existe une extension cron-quartz pour plus de flexibilité [help2](https://www.freeformatter.com/cron-expression-generator-quartz.html) exemple:  
`# 0 0/20 0,4 3 APR ? 2023` "Every 20 minutes starting minute 0, at 0h00 and 4h00, the 3rd of april 2023"  

Pour accéder au cron d'un PC distant en ssh :  
`ssh -p 2200 user@80.11.240.174`

