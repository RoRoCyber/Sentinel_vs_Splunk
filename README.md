# Sentinel KQL vs Splunk SPL
A lab comparing Splunk SPL with the Kusto Query Language (KQL) used in Microsoft Sentinel, using Azure Data Explorer as the KQL practice environment.

## Goal of the project
SIEMs are a passion of mine. I have experience in Kibana and a substantial amount in Splunk, so I wanted to compare Sentinel's KQL logging behavior relative to Splunk. I provided an LLM a dataset and asked it to generate me five challenges, then I wrote the queries in both Sentinel and Splunk to compare/contrast the behavior.

## Tools used
- Search Processing Language via Splunk (SPL)
- Azure Data Explorer (ADX)
- Kusto Query Language (KQL)
- Azure Data Explorer (ADX)

## Steps taken
### KQL Setup
Azure Data Explorer includes a collection of free database examples, provided from URL here: <a href=https://dataexplorer.azure.com/home>Azure Sample Data</a>. The sample table we're using is TitanShield_AuthenticationEvents

1. Load the URL, click Query
<img width="1266" height="653" alt="image" src="https://github.com/user-attachments/assets/2d56526b-232c-46f6-b550-1a346593929d" />

2. Type TitanShield_AuthenticationEvents and hit run to see the entire dataset. Download it to CSV.
<img width="1492" height="355" alt="image" src="https://github.com/user-attachments/assets/67a1fd20-150f-4ba4-91d1-d23820fd13a0" />

### Splunk Setup
The Splunk Free License is appropriate for a test lab scenario. This was done on a Windows 11 machine, pre-installed with WSL. 
1. Install Docker Desktop from <a href=https://docs.docker.com/desktop/setup/install/windows-install/>their official site.</a>
2. After installation, boot up Docker Desktop. Go to Settings, search for WSL and click "Enable integration with my default WSL distro." Hit apply.
3. Type in this command into WSL, ensuring to replace <<YourPasswordHere>> with a real password.
```
docker run -d -p 127.0.0.1:8000:8000 -e "SPLUNK_START_ARGS=--accept-license" -e "SPLUNK_GENERAL_TERMS=--accept-sgt-current-at-splunk-com" -e "SPLUNK_PASSWORD=<<YourPasswordHere>>" --name splunk splunk/splunk:latest
```
4. Log in via browsing to localhost:8000. (Username=admin)
5. Import your .csv. For this lab, I'll be importing the data into a new index "titanshield". 

## Challenges
### <ins>Challenge 1</ins>
>Retrieve all failed login attempts originating from the IP address 10.10.0.140. Display only the timestamp, username, hostname, and source IP address, sorted chronologically.

KQL:
```
TitanShield_AuthenticationEvents 
| where src_ip=="10.10.0.140" and result=="Failed Login"
| project timestamp, username, hostname, src_ip
| sort by timestamp asc
```

SPL:
```
index="titanshield" result="Failed Login" src_ip="10.10.0.140" 
| table timestamp username hostname src_ip 
| sort 0 timestamp
```

Findings: 
KQL does equality checks via ```==```, akin to Python or C++, while SPL does it as ```=```. There are data limitations in SPL, where certain commands have a predefined limit on the number of events they can process. By default, the ```sort``` command can only process 10k results. Using ```sort 0``` overrides that limitation, allowing the sort command to process any quantity of results.
<br>
<br>

### <ins>Challenge 2</ins>
>Identify the 10 users with the highest number of failed login attempts. Display each username and their total number of failed logins, sorted in descending order.

KQL:
```
TitanShield_AuthenticationEvents
| where result=="Failed Login"
| summarize attempts=count() by username
| top 10 by attempts
```

SPL:
```
index="titanshield" result="Failed Login" 
| stats count as attempts by username
| sort 10 -attempts
```

Findings:
There are syntax differences here. The language in KQL uses ```field = expression``` when naming aggregation results, whereas SPL uses ```field as variable```. This comes up frequently, but isn't universal. For example, SPL's eval is ```|eval field = expression```.
<br>
<br>

### <ins>Challenge 3</ins>
>Calculate the total login attempts, successful logins, failed logins, and percentage of failed logins for each user. Only return users with at least five authentication attempts and a failure rate greater than 60%.

KQL:
```
TitanShield_AuthenticationEvents
| summarize 
    SuccessfulLogin=countif(result=="Successful Login"),
    FailedLogin=countif(result=="Failed Login"),
    TotalAttempt=count()
    by username
| extend Percentage = 100.0 * FailedLogin/TotalAttempt
| where Percentage > 60 and TotalAttempt >= 5
```
SPL: 
```
index="titanshield" 
| stats count as TotalAttempts, 
    count(eval(result="Successful Login")) as SuccessfulLogin
    count(eval(result="Failed Login")) as FailedLogin
    by username 
| eval Ratio = (FailedLogin/TotalAttempts)*100
| where Ratio > 60 and TotalAttempts >= 5
```

Findings:
Datatypes proved to be a trouble here, particularly with the line:
```
| extend Percentage = 100.0 * FailedLogin/TotalAttempt
```
Earlier in the query, KQL returns SuccessfulLogin and FailedLogin as long variables. Longs only store whole numbers, so if you do something like:
```
| extend Percentage = (FailedLogin/TotalAttempt)*100
```
Your percentages all become 0% or 100%, rather than something like 73.62424245%. One resolution is to explicitly convert via using a ```todouble()```, such as via:
```
| extend Percentage = (todouble(FailedLogin)/TotalAttempt)*100
```
That seemed like an inelegant approach, so I tested some different variations. By putting 100.0 at the start, it makes the calculation:
```(real * long) / long```
forcing it to produce a real, keeping the decimals. Order of operations matters here, because if you reverse it to: ```(FailedLogin/TotalAttempt * 100.0)```, you get 
```(long / long) * real```
which is the 0%/100% problem again. This is contrasted by SPL; SPL performs arithmatic as floating-point when using an ```eval``` statement.  
<br>
<br>

### <ins>Challenge 4</ins>
>Identify source IP addresses responsible for failed login attempts against at least three distinct usernames within any fixed one-hour period. Display the source IP, time window, total failed attempts, number of distinct users targeted, and a list of those usernames.
KQL:
```
TitanShield_AuthenticationEvents
| where result == "Failed Login"
| summarize
    FailedAttempts = count(),
    TargetedUsers = make_set(username),
    DistinctUsers = count_distinct(username)
    by src_ip, bin(timestamp, 1h)
| where DistinctUsers >= 3
```
SPL:

```
index="titanshield" result="Failed Login" 
| bin _time span=1h 
| stats count as FailedAttempts
    values(username) as TargetedUsers
    dc(username) as DistinctUsers
    by src_ip _time
| where DistinctUsers>=3 
| table _time src_ip TargetedUsers DistinctUsers FailedAttempts
```
Findings:
An interesting thing is that for KQL, the bin (command to group results into time windows) is allowed to be contained within the grouping clauses. In SPL, I have to do bin as a separate command before stats. 
<br>
<br>

### <ins>Challenge 5</ins>
>Identify instances where a user experiences at least five consecutive failed login attempts followed by a successful login from the same source IP address within a 1-hour window. Display the username, source IP, number of consecutive failures, timestamp of the first failure, timestamp of the successful login, and elapsed time between them. Ensure that any successful login occurring between failed attempts resets the consecutive failure count.


KQL:
```
TitanShield_AuthenticationEvents
| project src_ip, username, timestamp, result
| sort by username asc, src_ip asc, timestamp asc
// Cumulatively iterate for each failed login until you reach a new user, successful login, or different IP. (Add result as new column)
| extend FailedAttempts = row_cumsum(iff(result == "Failed Login", 1, 0), 
    username != prev(username)  
    or prev(result) == "Successful Login"
    or src_ip != prev(src_ip)
    )
// Calculate login time vs 5 rows back (including other users/IPs). Add result as new column.
| extend Failure5Back=prev(timestamp,5)
| extend ElapsedTime = timestamp - Failure5Back
// Because >= 5 consecutive failed attempts, the ElapsedTime calculation is guaranteed to be from same user/IP.
| where result == "Successful Login"
       and FailedAttempts >= 5 and ElapsedTime <= 3600s
| project FailedAttempts, Failure5Back, SuccessfulLogin = timestamp, username, src_ip,  ElapsedTime
```

SPL:
```
index="titanshield" 
| eval UserIP = username."-".src_ip 
| transaction UserIP maxspan=3600s endswith="Successful Login" 
| where eventcount >=6 
| eval FailedAttempts = eventcount-1
| eval FirstFailure = strftime(_time,"%Y-%m-%d %H:%M:%S")
| eval SuccessfulLogin = strftime(_time+duration,"%Y-%m-%d %H:%M:%S")
| table FailedAttempts FirstFailure SuccessfulLogin username src_ip duration
```
Findings:
I can't tell if I loved or hated this, but it's neat. I intentionally approached this challenge differently in each language to demonstrate their respective strengths. In Splunk, the transaction command will group logs together based on a shared field. By using ```| transaction UserIP maxspan=1h endswith="Successful Login"```, it means "For each username and IP combination, group logs together that are within a 1 hour span where the last log is 'Successful Login'". Then it checks if there's >=6 events (5 failed + 1 successful). If so, it has met the required conditions. The ```_time``` associated with the duration command always pulls the first timestamp, so by adding the duration to the first failure, you get the time of successful login. 

In KQL, it was not that easy. I went for the approach of sorting the table by first sorting by users, then IP, then timestamps. This causes the data to be formatted like this:

| User   | IP                 | Timestamp         |
|--------|--------------------|-------------------|
|  A |  123.123.123.123 |  10:00:00|
|  A |  123.123.123.123 |  10:30:00|
|  A |  234.234.234.234 |  09:45:00|
|  A |  234.234.234.234 |  11:00:00|
|  B |  123.123.123.123 |  10:00:00|
|  B |  192.168.50.1 |  10:30:00|

Then using a cumulative sum, I increment for each failed login, resetting it when the username or source IP changes, or immediately after a successful login. After that math is done, it goes through each row and looks 5 back to calculate the duration. If there is a success after at least 5 failed logins, and the row 5 back is within 1 hour, then we know that those 5 failed logins have all been within 1 hour. The load-bearing command in Splunk is ```transaction```, in Sentinel it's ```row_cumsum```.

Note that the failure count, first failure timestamp, and elapsed time may differ between KQL and SPL, due to the differing logic in these queries. However, both queries returned the same usernames in this dataset. Based on Splunk's documentation, I expected a discrepancy between the results for events spanning exactly one hour, but testing proved otherwise. More on this under "Unexpected Finding". 

Simpler explanation: The Sentinel query counts **all** consecutive failed logins, then verifies that the five most recent failures occurred within one hour of the successful login. The Splunk query groups events within a one-hour window first, then evaluates the number of failed logins.

Visuals:
Splunk, only pulling the results within 1hr for username tabailey
<img width="1090" height="277" alt="image" src="https://github.com/user-attachments/assets/0b9a2fc6-df80-4ac5-b7ce-ac14a1e10c9b" />

Sentinel, counting consecutive failures until it reaches success, then looking 5 back.
<img width="1040" height="571" alt="image" src="https://github.com/user-attachments/assets/be778f3e-8277-4ed9-aa90-74ca76eb41ae" />
<br>
<br>

## Unexpected Finding
Splunk's documentation for Enterprise 10.6 <a href=https://help.splunk.com/en/splunk-enterprise/spl-search-reference/10.6/search-commands/transaction>linked here</a> states the maxspan as
> The events in the transaction must span less than the integer specified for maxspan. Events that exceed the maxspan limit are treated as part of a separate transaction.

The first sentence states an **exclusive** upper bound. In my SPL query, 3600s should be excluded. While comparing the results between KQL and SPL, I noticed that username mecrawford appeared on both query results, despite having a duration of exactly 3600s. Based on the documentation, I expected this result to only appear in KQL, as the query includes ```ElapsedTime <= 1h```. To investigate, I confirmed that mecrawford was included with maxspan=3600s but excluded with maxspan=3599s. After verifying the original timestamps, I generated a synthetic dataset using makeresults to rule out timestamp extraction issues. Transactions spanning 3,599 and 3,600 seconds were included, while 3,601 seconds was excluded. 

```
| makeresults count=6
| streamstats count as Row
| eval TestSpan = 3599 + floor((Row-1)/2)
| eval _time = 1700000000 + if(Row%2=0, TestSpan, 0)
| sort 0 -_time
| transaction TestSpan maxspan=3600s
| where eventcount=2
| table TestSpan duration eventcount
```
|Transaction duration|	Expected based on exclusive bound|	Actual result|
|--------------------|-----------------------------------|---------------|
|3599s|	Included|	Included|
|3600s|	<mark>Excluded</mark>| <mark>Included</mark>|
|3601s|	Excluded|	Excluded|

This demonstrates that in Splunk Enterprise 10.6.2.5, maxspan behaves as an **inclusive** upper bound despite the wording in the official documentation. I've submitted a report to Splunk about this behavior.

Visuals:
The ```transaction |maxspan``` behavior using the Titanshield dataset.
<img width="1292" height="808" alt="image" src="https://github.com/user-attachments/assets/c77910cc-4543-4ab6-a103-4064d4ca8a2a" />

The ```transaction |maxspan``` behavior using a synthetic dataset.
<img width="1339" height="504" alt="image" src="https://github.com/user-attachments/assets/b42457b3-c264-4568-9e68-1a32c1abd0f0" />


<br>
<br>

## What I Learned / Conclusion
They're both query languages for log analysis, but with their own nuances. KQL feels much more like a database language. While I was creating queries, testing started with "select column, drop others" (project), "add column" (extend), "reference previous row" ("prev"). Prev is an exceptionally neat concept and shows how KQL is arranged around tabular data. In KQL, I found myself thinking in rows and columns, while in Splunk I tend to think more in how to organize/correlate the existing named fields. 

The first four challenges were largely straightforward translations between the languages, with some interesting differences in syntax, data types, and aggregation functions. Challenge 5 was particularly interesting because the different implementations introduced differences in the actual detection logic and resulting measurements. Attempting to emulate behavior isn't always the cleanest way: different systems require different approaches. And do your own testing, don't always trust the documentation!

It also solidified that my favorite Splunk command is |transaction (despite its inefficiency...). 
