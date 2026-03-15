# DataBAse 201902-fordgobike-tripdata
## by Victor Lewis

## Dataset

> The basic information about dataset is :

Columns : 16 Columns

1.duration_sec
2.start_time
3.end_time
4.start_station_id
5.start_station_name
6.start_station_latitude
7.start_station_longitude
8.end_station_id
9.end_station_name
10.end_station_latitude
11.end_station_longitude
12.bike_id
13.user_type
14.member_birth_year
15.member_gender
16.bike_share_for_all_trip

We add some features and dropped others

wrangling steps : 

# import all packages and set plots to be embedded inline
# Read CVS file
# Take a copy of the Dataframe and Keep the Original DF1
# Remove missing values

# *** Find The Current Year to make the age is auto apdate ***
#  - Auto Date of Today 
#  - Change Auto YEAR of Today to float adding column ay_float
#  - Calc the age of members ( YEAR of Today is auto updated so we will get the update age )
#  - Check the Calc of members age ( YEAR of Today is auto updated so we will get the update age )

# *** Fixing Types of Time and Date ***


Rows :
183413 rows

##################################################################################################
## Summary of Findings  :
##################################

I found that the Duration in Minutes skweed to the right less than 30 minutes,
The most members Ages are from 26 to 36 years old,

the minimum riding on weekends on Saturdays and Sundays.
But Thursday and Friday is High usage by Customer.

The most start_time_hours are 2 o'clock and 3 o'clock for Others and females

##################################################################################################
## Key insights for Presentation
##################################

# *** Univariate  Exploration ***

# 1 - Renting the bikes more than one day
# Chart for days renting 

# Most of them return the bike in the same day

# When we make chart taller a littel of them return the bike in two day

# 2A - The duration time of renting (Per Minites )
# 2B - The duration time of renting (Per Hours )

# Most of riding less than 1.5 hours

# 3 - The Members Ages ?
we find that Max Age = 143 years is unbelivable number

The most members Ages are from 26 to 36 years old

# Average of Ages 36

# Minimum of Ages 20

# Maximum of Ages 80


# 4 - The Gender Destrubition

# 5 - The Types Destrubition

Subscriber    158516
Customer       16631


# *** Bivariate    Exploration ***

# 6 - Relation between the Weekday renting and Gender

the minimum riding on weekends Saturdays and Sundays

# 7 - Relation between the Weekday renting and Types

Saturday and sunday is low usage by subscriber
Thursday and Friday is High usage by Customer

# 8 - Relation between Gender and Duration

# *** Multivariate    Exploration ***

# 9 - Relation between the start_time_hour , Type and Duration

the most start_time_hours are 2 and 3 for customers

# 10 - Relation between the start_time_hour , Gender and Duration

The most start_time_hours are 2 and 3 ( as we explore before ) for Others and females

# 11 - The Relation between the End_time_hour , Type and Duration
The most End_time_hours are 0 , 1 , 4 and 5 for Customers
