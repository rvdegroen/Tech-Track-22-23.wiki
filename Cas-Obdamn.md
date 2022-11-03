# Table of Contents

- [Who is Cas Obdamn?](#Who-is-Cas-Obdamn?)
- [](#)

# Who is Cas Obdamn?

Cas Obdamn is a data engineer from DEPT. Cas will explain why managing large datasets properly is important. He will also explain how the skills we'll be learning can be used in a professional enviroment. He also said he works for digital marketing.

# Introduction

Cas explained in his introduction that you always need to test your assumptions.

# DEPT Office

In the office, you have different depratments, such as branding advertisement, design tech and digital marketing. As earlier explained, Cas works in the digital marketing department if I understood him correctly.

They're doing a lot of automation, but being creative is still very important. Within the company, you could be more on the context creativity side or on the data science side (creative) or on the data science side (heavier in tech, where Cas works in).

## Digital Marketing Department

Within the Digital Marketing (DM) department, alot of work gets automated, such as all kinds of user journeys. The marketing cloud team works alot with this.

### Personalised Approach

To be able to market your product as good as possible you need to collect alot of user data an for this you'll need a personalised approach. You also need to know your audience and their "customer journeys". DEPT works alot with persona's and different kinds of customer journeys, because everyone wants to buy the product for a different reason. The whole team thinks about all of these aspects.

### Law & Tech are Limiting Data

You also have to keep in mind that sometimes you can't always acquire the data you'll need: tech can be limiting. Sometimes it's not allowed to get certain data due to the law for privacy reasons.

## Branding Advertisment & Design Tech

A big part of DEPT is also context creativity. It's a less bigger part of digital marketing. Context creativty has everything to do with creating visualizations and brandings. Nowadays you don't stand out if you don't have an unique branding.

## Teams and reposibilities

There are different teams with each their own resposibilities within the DEPT company:

On the CLIENT side we got:

- product owner
- data expert
- analist
- connectior
- PROJECT MANAGER (between CLIENT & DEPT)

On the DEPT side we got:

- PROJECT MANAGER (between CLIENT & DEPT)
- strategist
- technical analasit
- data engineer (Cas)
- data science

## Team Collaboration

With every use cases are different teams involved.

1. Within the company: Imagine being a spider, because you belong with Marketing, and you need to communicate with other departments.
2. You usually need to wait on the costumer to get permission.

# Components of an Data Architecture

There are several components of an data architecture:"

1. Customer Data
2. Business Intelligence (BI)
3. Machine Learning
4. Data Activiation

Cas sometimes works with different teams

# Exmaple: Components of an Data Architecture

## To make these components of an data architecture more insightful, Cas had created a generic architecture to put a real-time case in perspective.

topics: possible use cases

[LEFT OF HEREEEE]
example of what cas has done alot : (afgelopen 2 jaar die ze hebben verkocht, gedaan, ontwikkeld)

hij heeft veel:

1. supply and demand (voorraden, slimmer inkopen, slimmer sparen)
2. conversion intent
3. product scoring
4. attribution (welke bronnen is niet gebiased naar google?)

thema’s:

data quality

eaudience rageting/exclusion

dynamic content

operational excellence

example overall roadmap:

1. sales team goes to work >

data discovery (hoe slecht is het bij de klant)>

1. project setup & roadmap (requirements kunnen veranderen)>

avengers assemble (team opstellen, kan verschillen) >

1. project stats >

iterative sprints

talen die ze gebruiken;: cas is de hele dag bezig in:

- python
- sql (databronnen)

minder vaak:

cloud provisiong, infrastructuur opzetten, data activatie op de wesbite

- bash
- terraform (templating script taal voor automatiseren van cloud services)
- javascript

tech: generic archictecture

stap 1: data: de “wat”

1. ding blijft hetzelfde: de bronnen (site, app, offline, crm, media) >
2. extract transform load (ELT): staging database, dan in een productie database (dit is de kern van de data )

   - retrieve data from a source (API, FTP)

   software: integration tooling

   - adverity, fivetran, google cloud functies: google cloud (free tier) beam (beam), custom code, apache airflow (grote klanten met data pipelines, van a naar b an transform naar x, geschreven in python)

3. data warehouse / data lake

   - optimised fpr ingesting tranforming and exporting large datasets
   - kleine klanten alleen data warehouse, grote klanten soms data warehouse of data lake

   software;

   - snowflake (meets volwassen)

   minder goed ondrhoudne:

   - google bigquery
   - azure synpase (vaak gericht op azure somthing)
   - aws redshift

4. activation application = je stuurt de data naar de bron mee, in business intellegine tool. stuur je data naar:

   tools:

   - ml
   - power BI (business intelligence)
   - other:
     - SFMC
     - analysis
     - apis
       hoe maak je het bruikbaar? met sql modellen en dat doen ze met:
     - DBT (SEQUEL with jinja?)

machine learning different flavours

1. supervised (meest gebruikt, omdat sommige data bronnen heel goed gelabeled zijn)
2. unsupervised
3. reinforcement

business intelligence (alles is heel belangrijkt)

1. marketing kpis - marketing
2. operational kpis - gata over verkopen, wachttijden, hoe gaat in distributie centrum
3. measurement kpi’s among others - alles wat er niet tussen valt

- 3 kern zaken: attributie, supply demnad

voorbeeld klant:

projecT:

1. woring for online intellinge within randstap groeps marketing department
2. finished and or maintinging 6 use cases all bi or ml related
3. working with a team of 9 deptsers, 5 randstad marketing analysts

randstad tech stack

- cloud: google cloud platform
- integration tools: apache airflow, cloud functions
- data warehouse: bigquery, google cloud storage
- BI software: google data studio, tableau
- data modeling: data building tool
- ml:
- project management

bij randstad doen ze:

CONVERSION INTENT

wat is conversion intent?

- je googled naar laptop en je ziet ineens laptop als andere advertenties
- ze hebben dit van google nagebouwd: ze hebben alleen google analaytics dataset nodig

1. uses google analytyics data to train an algorithm (fijne data, wel concreet web sessie halen, cas doet dat)
2. supervised algorithm trains on web sessions w. conversions (data scientist)
3. algorithm puts users in three buckets: (3 mensen nodig, met 10 sollicitaties vervuld, dus low bocket nodig) (cas met data scientisct)
   1. low
   2. middle
   3. high
4. buckets get pushed to gmp and facebook ads
5. markeets can use the bucket to r-target

voorbeeld architecture voor dit porject :

google analtyics > google big query >< dbt - google big query>< vertex ai supervist learning algorithm training > airflow> foogle, facebook ads

DEPT:

- front-end developers traineeship
- intern fornt-end devs]
- analystics engineers
- BI consultants

---

voor duidelijkheid:n eerst roadmap, dan de architecture

- in big query of snowflake heb je een ui waar je zelf je datasets kan maken ipv zelf je data schrijven (met excel)
- met power bi kan je verschillende dashboards bouwen en dta op verschillende manieren kan je laten zien
- ml staat voor machine learning, het algoritme wat dat leert en het herkennen van patronen
- dbt is vor het harmoniseren van de data

cas mailen: cas.obdam@deptagency.com?

reflectie:
