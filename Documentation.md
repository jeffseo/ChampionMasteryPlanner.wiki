**ChampionMasteryPlanner** is a web application designed to display relevant champion mastery information for summoners. The site helps one pre-plan and schedule the number of games required to be played, for a given champion, to achieve his or her desired mastery point goal or mastery level goal.

This web application provides for the user an easy way to view any relevant champion mastery point information for all champions. Our tools easily allow the user to get a better sense of the time required to achieve a certain mastery level from their current progress, which would have previously been harder to calculate.

***

Jump to: [Installation](#installation) - [Framework](#framework) - [Formula Methodology](#methodology) - [Problems and Solutions](#problems-and-solutions) - [Riot API](#riot-api) - [Lessons Learned](#lessons-learned) - [Tools](#tools) - [Future Development Opportunities](#future-development-opportunities) - [About us](#about-us)

## Installation
1. Clone this repo: ```git clone https://github.com/jfseo/ChampionMasteryPlanner.git```
2. Install python (2.7.11)
3. Install the python modules:
  * Django (1.9.6)
  * requests (2.9.1)
4. Copy & paste your Riot API key into the RIOT_API_KEY file
5. Through command prompt, run: ```python manage.py runserver```
6. If no errors, open up a browser (chrome preferred) and navigate to: http://127.0.0.1:8000/

## Framework
The Champion Mastery Planner web app is built using the **Django** framework. Given that we were both familiar with Python, we chose to utilize Django since it is a collection of Python libs that allows developers to quickly and efficiently create a quality Web application. Through research, we learned that Django was suitable for both front end and backend development. For front end, Django helps with data selection, formatting and display. It features URL management and a templating language. For backend, Django supports ORM which lets developers manipulate data source with ease, forms to process user input and validate data, and tons of other tools. For other back end tasks Django did not provide, it was simple enough to create our own features through Python.

## Methodology
The major question that appeared was "How do we know how many Champion Mastery Points a user gains every game?". The formula for champion mastery points was not made public. Thus, we had to create our own models that attempt to mimic the actual formulas for point gain. We began collecting data from our friends and recorded various potential factors that affect champion mastery point gain for each game (i.e. duration of game, win or loss, Grade achieved, creep score, etc). We also decided to ignore separating the party bonus factor as this is too variable (a summoner won't ALWAYS have the same party bonus for EVERY game they play). After analyzing the data, it appeared that the two most influential factors for champion mastery point gain are:
- The duration of the game, and
- Whether the game was a win or a loss.

It also appeared that point gain is linearly dependent on duration of the game. Thus, we created two linear regression models (see ChampMasteryData.xlsx): one for wins and one for losses. For each model, we plotted point gain against duration of game and fitted a line. The two lines became our models for Champion Mastery point gain.

Note: Due to time constraints, we were unable to obtain a large dataset to better mimic the true formula for champion mastery point gain. Our models are a rough estimate, at best. In the future, we would like to continue collecting data to increase the accuracy of our model.

Note 2: For the pages that state "X number of games required", we assumed that each game would last for 35 minutes.

!![alt tag](https://github.com/jfseo/ChampionMasteryPlanner/blob/master/images/winloss.png)

## Problems and Solutions
1.  **Same origin policy:** Initially, our project consisted of a single html page and resources(CSS/JS). We created all our functions related to Riot API calls within Javascript and sent requests using XMLHttpRequest. Although it worked through Safari (Mac OSX), we realized that on other browsers, it hit an issue known as the same origin policy. To our understanding, this issue occurs when requests are sent directly from the browser. To fix, we learned that what we required was a backend server to send requests, manipulate the response data, and output to a html page. This lead us to investigate potential frameworks to develop our web application. Fortunately, since we both knew Python, we chose Django as the framework and imported all API Function calls created in Javascript into Python.

2. **No Detailed Champion Mastery Point Gain & Limited Time:** Riot has not publicly released a detailed formula for calculating the exact number of mastery points gained for a game (all we know is that it includes the summoner’s performance, the summoner’s team’s performance, duration, win/loss, etc). As such, we had to create our own models for the formulas. Because we had limited time, our model may not be fully accurate. We would have liked more time to collect more data to increase the accuracy of the model. 

3. **Individual Champion Hextech Shows Wrong Value:** On each champion page, we listed whether or not a hextech box was available for that champion. The Riot API call for individual champion mastery information (/championmastery/location/{platformId}/player/{playerId}/champion/{championId}) shows the wrong value for chestGranted. We had to use the function that returned ALL champions and look for the champion in question to find the correct chestGranted value. 

## Riot API
To incorporate Riot API with our web app, we developed a python class object called RiotAPI.py which includes functions for each different API call we needed for the app. We initialize the object with a region and a Riot API Key. We stored a multitude of URLs as constants which are used as request strings to Riot's API server. We also utilized python module Requests, which allows the process of sending and receiving requests to servers simpler. From the response, we parse the JSON object and grab the data we need.

## Lessons learned
1. Web development practices (html, css, javascript)
2. Application program interface (API): Through this contest, we gained a better understanding of how to use API calls and the proper web framework to support it.

## Tools
The list of tools we used include:
* Programming/Scripting Language: Python, Javascript
* Web Development Framework: Django, HTML, CSS
* Version control system: Git (Github)

## Future Development Opportunities
* Implement a database to store champion mastery points per player. From this we can implement:
  * Champion mastery point leaderboard for each champion
* Add feature to compare your mastery points with a friend
* Add ability to share to social medias
* Accomodate future champion mastery levels 6 & 7

## About us
This project was created as a submission in the [2016 Riot API Contest](https://developer.riotgames.com/discussion/announcements/show/eoq3tZd1). Currently, we are two aspiring student developers hoping to gain a foothold into the tech sector.