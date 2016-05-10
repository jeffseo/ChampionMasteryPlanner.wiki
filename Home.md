**ChampionMasteryPlanner** is a web application designed to display relevant champion mastery information for summoners. The site helps you schedule ahead how many games are needed to be played for a given champion to achieve a desired mastery points. 

***

Jump to: [Installation](#Installation) - [Framework](#Framework) - [About us](#About us)

## Installation (Development)
1. Install python (2.7.11)
2. Install the python modules:
  * Django (1.9.6)
  * requests (2.9.1)
3. Copy & paste your Riot API key into the RIOT_API_KEY file
4. Through command prompt, run: ```python manage.py runserver```
5. If no errors, open up a browser (chrome preferred) and navigate to: http://127.0.0.1:8000/

## Framework
The Champion Mastery Planner web app is built using the **Django** framework. Given that we were both familiar with Python, we chose to utilize Django since it is a collection of Python libs that allows developers to quickly and efficiently create a quality Web application. Through research, we learned that Django was suitable for both front end and backend development. For front end, Django helps with data selection, formatting and display. It features URL management and a templating language. For backend, Django supports ORM which lets developers manipulate data source with ease, forms to process user input and validate data, and tons of other tools. For other back end tasks Django did not provide, it was simple enough to create our own features through Python.

## About us
This project was created as a submission in the [2016 Riot API Contest](https://developer.riotgames.com/discussion/announcements/show/eoq3tZd1). Currently, we are two aspiring student developers hoping to gain a foothold into the tech sector (what?).