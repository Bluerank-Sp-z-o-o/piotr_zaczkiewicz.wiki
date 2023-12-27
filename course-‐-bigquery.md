# SQL Examples
## Event Exploration
Count Sessions Across A Static Date Range
```sql
select
    event_date,
    count(event_name) as sessions
from
    `simoahava-com.analytics_206575074.events_*`
where
    event_name = 'session_start'
    and _table_suffix between '20210501' and '20210510'
group by
    event_date
order by
    event_date desc
```
Count Sessions Across A Dynamic Date Range
```sql
select
    event_date,
    count(event_name) as sessions
from
    `simoahava-com.analytics_206575074.events_*`
where
    event_name = 'session_start'
    and _table_suffix between '20210501' and format_date('%Y%m%d', date_sub(current_date(), interval 1 day))
group by
    event_date
order by
    event_date desc
```
Count Sessions Across Event And Intraday Tables
```sql
select
    event_date as date,
    count(event_name) as sessions
from
    `simoahava-com.analytics_206575074.events_*`
where
    regexp_extract(_table_suffix, '[0-9]+') between '20210501' and format_date('%Y%m%d', current_date())
    and event_name = 'session_start'
group by 
    date
order by
    date desc
```
Count Sessions By Part Of Week
```sql
select
    event_date as date,
    case
        when extract(dayofweek from parse_date('%Y%m%d',event_date)) in (1,7) then 'weekend'
        else 'week' end as part_of_week,
    count(event_name) as sessions
from
    `simoahava-com.analytics_206575074.events_*`
where
    _table_suffix between '20210501' and format_date('%Y%m%d',date_sub(current_date(), interval 1 day))
    and event_name = 'session_start'
group by 
    date
order by
    date desc
```
Count Sessions By Part Of Day
```sql
select
    case
        when extract(dayofweek from parse_date('%Y%m%d',event_date)) in (1,7) then 'weekend'
        else 'week' end as part_of_week,
    case
        when extract(hour from timestamp_micros(event_timestamp)) between 0 and 5 then 'night'
        when extract(hour from timestamp_micros(event_timestamp)) between 6 and 11 then 'morning'
        when extract(hour from timestamp_micros(event_timestamp)) between 12 and 17 then 'afternoon'
        else 'evening' end as part_of_day,
    count(event_name) as sessions
from
    `simoahava-com.analytics_206575074.events_*`
where
    _table_suffix between '20210501' and format_date('%Y%m%d',date_sub(current_date(), interval 1 day))
    and event_name = 'session_start'
group by 
    part_of_week,
    part_of_day
order by
    sessions desc
```
**Key Takeaway #1**  
You get 1 terabyte of query processing for free each month with Google BigQuery. When running your queries, focus on the number which explains how much data will be processed by the query. That’s the number you need to optimize against to make sure your queries won’t end up costing you a lot of money.

**Key Takeaway #2**  
The event_date and event_timestamp dimensions are useful for understanding when the hit happened, but you need to transform and format them first if you want to show them in a more readable format in the query results OR if you want to do calculations with them.

**Key Takeaway #3**  
WHERE and GROUP BY will be among the most common SQL expressions you’ll use in your queries. WHERE lets you filter the FROM table to only include specific rows as the target of the query (great way to get those costs down!) and GROUP BY lets you group values together in case you want to run calculations or aggregations with them.
## User Dimension
Count Unique Users
```sql
select
    count(distinct user_pseudo_id) as users
from
    `simoahava-com.analytics_206575074.events_20210601`
```
