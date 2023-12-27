'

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
## User Dimension
