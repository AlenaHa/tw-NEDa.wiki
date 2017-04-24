# `Databases`

The data about the earthquakes in Nepal and other important information is stored into an Oracle SQL database.
The database contains five tables(+ two for maintaining the relationship many to many), with information regarding :
***
*Earthquakes*:  brings important information such as latitude, longitude, magnitude, depth, date and the zone affected by the earthquake. 
***
*Population* : offers information regarding the population situated in a certain location of interest of an earthquake based on age, gender and the support offered by ong’s.
***
*Ong*: sums up the involved ONG’s that activate in certain locations of the  earthquakes and the carried out activity types made in order to help the population affected by the disaster.
***
*Supplies*: gives information regarding the received supplies like: type, quantity and category.
***
*Location*:  offers information related to Nepal earthquakes zones of interest. 
***
> `Database usage in user interaction`
***
The tables constitute the base on which the view-modes are built on. The user has the possibility of playing with the information he wants. 

#### `Constraints:`
>
>1. _*ONE-to-ONE*_
> * one POPULATION belongs to one LOCATION
> * one LOCATION belongs to one POPULATION
>
>2. _MANY-to-ONE_
>* one/many EARTHQUAKE affect one  LOCATION  
>
>3. _MANY-to-MANY (LOCATION - ONG_)
> * one/many LOCATION benefit from one/many ONG
> * one/many ONG apply to one/many LOCATION
>
>4. _MANY-to-MANY_
> * one/many LOCATION benefit from one/many 
> * one/many ONG apply to one/many SUPPLIES
***
>  Database Diagram
***

![alt text](https://github.com/AlenaHa/tw-NEDa/blob/master/tw-NEDa-backend/src/main/resources/tables-diagram-NEDa.png "Use-Case diagram")
