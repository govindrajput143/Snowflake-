-- DATABASE banya 
create  or replace database theretype;
use theretype;
-- SCHEMA  banya 

create or replace schema theretypeschema;
use schema theretypeschema;
--  External stage 
create or replace stage threestage
url = 's3://projectregex'
credentials = (
    aws_key_id = 
    aws_secret_key = 
);

desc stage threestage;


list @threestage;

create or replace table bronze_json (raw variant);

copy into bronze_json 
from @threestage/iot_events_batch_01[1].json
file_format = (type = 'json' strip_outer_array=TRUE);

select * from bronze_json;

select raw, raw[0],raw[0]:device_id::string from bronze_json;
