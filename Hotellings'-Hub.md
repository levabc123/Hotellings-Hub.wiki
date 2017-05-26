Commodity Hubs are usually small areas, where the delivery of a trading standard has to take place. An example is the WTI crude oil contract (to be delivered in Cushing/Oklahoma).

But the concept can be generalized to wide spatial areas, if the ratio of transport costs to varioius areas from the source of the commodity is stable. It requires then, that the trading standard contract defines
these ratios and that the price of the commoditiy depends where it is finally delivered.

The following software allows to keep track of all possible delivery sites (database) and display them anonymized in circles on a published map.
Each circle displays the deviations from typical average transport costs F. 
It is then possible to construct a "securization" (known from finance) of contracts of physical delivery and to create a Market Place, where one and the same contract is traded. The final commodity price in each region will depend on the 
chosen delivery area by a formula like F=PxM+F(1+fi), where
P: price per unit
M: units (may be restricted to full truck load)
F: basis freight
fi: freight deviation by delivery area

# Theory

The theoretical basis is 'Hotellings law', stating that it is often preferable for producers (general 'Oligopolists') to make products similar. In the original work by Harold Hotelling Ice Cream ('commoditiy') Sellers ('Producers') were trying to find the best position of their Ice Cream Waggon ('Production facilities') at a beach. Hotelling found that under certain assumtions it is optimal for them, that they choose exactly the same position. 

If the position of the production facilities can not be changed, and the producers are transporting the commodity towards the consumer, they may still choose similar selling contracts to avoid (maybe illegal) consumer discrimination.

This software allows to define and display the contracts online, so that every consumer can see that there is no (or small) discrimination in the contract standard and it really reflects the different freight costs.

# Screenshots
## 1. Example Data 
here airports in US partitioned in two contract regions (east / west)

![example data for consumers in two price regions (west/east)](https://github.com/levabc123/Hotellings-Hub/blob/master/pictures/screenshot2.png)

## 2. Formula Caculator 
with market prices as input, it calculates for every destination area the 
final price as E=PxM+F(1+fi), where P,M and F are input and fi are the freight corrections to be defined
by the standardized Hub conctract

![Formula Calculator](https://github.com/levabc123/Hotellings-Hub/blob/master/pictures/screenshot1.png)

## 3. 'Mouse Over' effect 
shows particular prices for each area (further delivery details may be added)

![Mouse Over effect](https://github.com/levabc123/Hotellings-Hub/blob/master/pictures/screenshot3.png)

## 4. Database 
![Mouse Over effect](https://github.com/levabc123/Hotellings-Hub/blob/master/pictures/screenshot4.jpg)
Tables:  
punkte - contains the possible delivery areas as circles  
ALL2012 - all possible sites  
->companies - shall represent a very simple CRM system   
->site_types - classifies the possible delivery sites (e.g. airports, refineries, power plants,...)  
regions - possible contract regiones names (their key is rgb color code)  
->region_tiles - defines rectangulars by upper left point (p1N/p1O) and lower right point (p2N/P2O) that shall be classified by colors; one ore more rectangulars of the same rgb code define a contract region; each rectangular has a center (CenterN/CenterO), thus a region defined by several rectangulars has several centers(-> see dist,alpha);
  
Views:  
dist - calculates appoximate air distance between center of delivery area and the region center is
is situated in  
alpha - calculates appoximate angle between vector between center of delivery area and the region 
center is is situated relative to straight east  
ALL2Point - maps all sites to all delivery areas it is situated in (using distance approximation)  
select_all - list of all sites  
select_biodiesel - list of all sites with type 'biodieselplant'  
select_airport - list of all sites with type 'airport'  

