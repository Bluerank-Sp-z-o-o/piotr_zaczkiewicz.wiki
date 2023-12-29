# SQL in BigQuery - Knowledge Compendium
BigQuery documentation: https://cloud.google.com/bigquery/docs/reference/standard-sql/query-syntax  
SQL Tutorial: https://www.w3schools.com/sql/default.asp

The examples were prepared based on the "Query GA4 Data in Google BigQuery" course for the "simoahava-com" resource. To gain access to it, you must provide your e-mail address in the tab at the beginning of the course: https://www.teamsimmer.com/my-account/edit-account/

## Event Exploration
#### Count Sessions Across A Static Date Range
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
#### Count Sessions Across A Dynamic Date Range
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
#### Count Sessions Across Event And Intraday Tables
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
#### Count Sessions By Part Of Week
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
#### Count Sessions By Part Of Day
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
#### Count Unique Users
```sql
select
    count(distinct user_pseudo_id) as users
from
    `simoahava-com.analytics_206575074.events_20210601`
```
#### Group Users By Year Of Their First Visit
```sql
select
    extract(year from timestamp_micros(user_first_touch_timestamp)) as year_first_touch,
    count(distinct user_pseudo_id) as users
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    year_first_touch
having 
    year_first_touch is not null
order by
    year_first_touch desc
```
#### Group Users By Acquisition Campaign
```sql
select
    traffic_source.source,
    traffic_source.medium,
    traffic_source.name as campaign,
    count(distinct user_pseudo_id) as users
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    source,
    medium,
    campaign
order by
    users desc
```
#### Group Users By Geographical Location
```sql
select
    geo.continent,
    geo.country,
    nullif(geo.city,'') as city,
    count(distinct user_pseudo_id) as users
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    continent,
    country,
    city
order by 
    users desc
```
#### Group Users By Technology
```sql
select
    device.category,
    device.operating_system,
    device.operating_system_version,
    device.language,
    device.web_info.browser,
    device.web_info.browser_version,
    device.web_info.hostname,
    count(distinct user_pseudo_id) as users
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    category,
    operating_system,
    operating_system_version,
    language,
    browser,
    browser_version,
    hostname
order by
    users desc
```
**Key Takeaway #1**  
The user_id dimension can be manually populated for logged in users, and it’s by nature cross-device and cross-session. The user_pseudo_id dimension is automatically generated with a cookie identifier (on browsers) or a device identifier (on apps), and it identifies a single browser or device. In this course, we will mostly focus on the latter.

**Key Takeaway #2**  
Use COUNT(DISTINCT <column>) to count unique occurrences of values in the column. This is a great way to understand, for example, how many unique user_pseudo_id values (i.e. “users”) there are in the data table.

**Key Takeaway #3**  
A RECORD (also known as a STRUCT) is a nested field data type. You can use it to group columns together logically. For example, address.street_name could be used to distinguish from store.street_name, even though the two have the same (final) column name.
## User Properties
**Unnest All User Properties**
```sql
select
    user_pseudo_id,
    key,
    value.string_value
from
    `simoahava-com.analytics_206575074.events_20210601`
    cross join unnest(user_properties)
where 
    user_pseudo_id = '1467032112.1598377364'
group by 
    user_pseudo_id,
    key,
    value.string_value
```
![image](https://github.com/Bluerank-Sp-z-o-o/piotr_zaczkiewicz/assets/131984930/2028e854-a73d-4ff5-b4d4-83bcb6003e4c)  
UNNEST takes a single argument: the array or repeated field that you want to unpack.  
  
#### Unnest A Specific User Property
```sql
select
    user_pseudo_id,
    value.string_value as visitor_status
from
    `simoahava-com.analytics_206575074.events_20210601`,
    unnest(user_properties)
where 
    key = 'visitor_status'
group by 
    user_pseudo_id,
    value.string_value
```
![image](https://github.com/Bluerank-Sp-z-o-o/piotr_zaczkiewicz/assets/131984930/2bd26ea1-a48d-4685-9832-f3e8785c1db1)  
#### Access A User Property With A Scalar Subquery
```sql
select
    user_pseudo_id,
    max((select value.string_value from unnest(user_properties) where key = 'visitor_status')) as visitor_status
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    user_pseudo_id
having 
    visitor_status is not null
```
![image](https://github.com/Bluerank-Sp-z-o-o/piotr_zaczkiewicz/assets/131984930/a100da68-7f65-40ca-952e-f29b868ad277)  
MAX returns the largest (“maximum”) non-null value for the input. As an aggregate function, it combines nicely with GROUP BY, returning either a valid value or a null, but never a null if there’s also a valid value available.  
  
#### Access Multiple Properties With Scalar Subqueries
```sql
select
    user_pseudo_id,
    max((select value.string_value from unnest(user_properties) where key = 'visitor_status')) as visitor_status,
    max((select value.string_value from unnest(user_properties) where key = 'custom_client_id')) as client_id,
    max((select value.string_value from unnest(user_properties) where key = 'loyalty_level')) as loyalty_level
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    user_pseudo_id
```
#### Combine User Properties With Other User Data  
```sql
select
    user_pseudo_id,
    timestamp_micros(user_first_touch_timestamp) as user_first_touch_timestamp,
    traffic_source.medium,
    max((select value.string_value from unnest(user_properties) where key = 'visitor_status')) as visitor_status,
    max((select value.string_value from unnest(user_properties) where key = 'custom_client_id')) as custom_client_id,
    max((select value.string_value from unnest(user_properties) where key = 'loyalty_level')) as loyalty_level,
    countif(event_name = 'session_start') as number_of_sessions
from
    `simoahava-com.analytics_206575074.events_20210601`
group by 
    user_pseudo_id,
    user_first_touch_timestamp,
    medium
order by
    number_of_sessions desc
```
![image](https://github.com/Bluerank-Sp-z-o-o/piotr_zaczkiewicz/assets/131984930/c4eb5cc8-7fce-4e62-b2cf-615c774e2a07)  
COUNTIF is an aggregate function that takes a condition expression as its argument. If the condition evaluates to true, then the counter is incremented.
  
**Key Takeaway #1**  
BigQuery aligns data in rows and columns. Each column can only contain a single value. With repeated fields, that single value can actually store more than one row of data itself.

**Key Takeaway #2**  
Repeated fields are extremely useful when there is a range of information that needs to be added to a single row, but it’s uncertain how large that range is from one hit to the next. User properties are a great example of this. Some hits might have zero user properties, some might have just one, and some might have seven.

**Key Takeaway #3**  
To access the information in a repeated field, it needs to be UNNESTed first. When you run the UNNEST command against a repeated field, BigQuery extracts just the rows in the repeated field into a temporary data table, which can then be CROSS JOINed together with the original. A CROSS JOIN combines all rows in the original table with all rows in the temporary table, resulting in the repeated field being spread into its own rows in the query result.
