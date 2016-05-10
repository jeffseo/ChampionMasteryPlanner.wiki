**ChampionMasteryPlanner** is a web application designed to display relevant champion mastery information for summoners. The site helps you schedule ahead how many games are needed to be played for a given champion to achieve a desired mastery points. 

***

Jump to: [Installation](#installation) - [Framework](#framework) - [Formula Methodology](#methodology) - [About us](#about-us)

## Installation
1. Install python (2.7.11)
2. Install the python modules:
  * Django (1.9.6)
  * requests (2.9.1)
3. Copy & paste your Riot API key into the RIOT_API_KEY file
4. Through command prompt, run: ```python manage.py runserver```
5. If no errors, open up a browser (chrome preferred) and navigate to: http://127.0.0.1:8000/

## Framework
The Champion Mastery Planner web app is built using the **Django** framework. Given that we were both familiar with Python, we chose to utilize Django since it is a collection of Python libs that allows developers to quickly and efficiently create a quality Web application. Through research, we learned that Django was suitable for both front end and backend development. For front end, Django helps with data selection, formatting and display. It features URL management and a templating language. For backend, Django supports ORM which lets developers manipulate data source with ease, forms to process user input and validate data, and tons of other tools. For other back end tasks Django did not provide, it was simple enough to create our own features through Python.

## Methodology
The major question appeared was "How do we know how many Champion Mastery Points a user gains every game?". The formula for champion mastery points was not made public. Thus, we had to create with models that attempt to mimic the actual formulas in question. We began collecting data from our friends. We recorded various potential factors that affect champion mastery point gain for each game (i.e. duration of game, win or loss, Grade achieved, creep score, etc). We also decided to ignore the party bonus factor as this is too variable (a summoner won't ALWAYS have the same party bonus for EVERY game they play). After analyzing the data, it appeared that the two most influential factors for champion mastery point gain are:
1) The duration of the game, and
2) Whether the game was a win or a loss.
It also appeared that point gain is linearly dependent on duration of game. Thus, we created two linear regression models (see ChampMasteryData.xlsx): one for wins and one for losses. For each model, we plotted point gain against duration of game, fitted a line. The two lines became our models for Champion Mastery point gain.

Note: Due to time constraints, we were unable to obtain a large dataset to better mimic the true formula for champion mastery point gain. Our models are a rough estimate, at best. In the future, we would like to continue collecting data to increase the accuracy of our model.

## About us
This project was created as a submission in the [2016 Riot API Contest](https://developer.riotgames.com/discussion/announcements/show/eoq3tZd1). Currently, we are two aspiring student developers hoping to gain a foothold into the tech sector (what?).