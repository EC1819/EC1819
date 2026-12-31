# Hi, I'm Manny

I'm Emmanuel Canizales, a computer science student at **Northeastern University** (Khoury, class of 2028, 3.89 GPA), based in Boston.

Most of my projects start with something from my own life. I lift and climb, so I built the training journal I wanted to use. I got curious about how a climber learns a route, so I'm teaching a virtual one. I made a small game for my siblings, and that turned into four versions of tic-tac-toe.

What I like most is **software that makes its own choices**, and then checking honestly whether those choices are any good.

## What I'm building

### [Virtual Climber](https://github.com/EC1819/virtual-climber)

A simulated climber that tries a wall, falls, and gets better. It started with an evolutionary algorithm. Now two small neural networks give it one attempt at a wall it has never seen.

- After practicing on its own falls, it finished **80% of climbs on new walls, up from 72%** (448 climbs, tested once on walls nothing had used before)
- You can change its height, weight and hand strength, and watch how the climb changes

`Python` `PyTorch` `NumPy` `pygame`

### [Fitness Tracker](https://github.com/EC1819/Fitness-Tracker)

My private journal for lifting and climbing, built for my phone. It has a live workout logger, a climbing log, weekly check-ins and my training plan.

- **Claude can read my logs and suggest plan changes, but only I can approve them.** The backend also refuses any suggestion that raises the load on an exercise where I recently logged pain
- React, a Spring Boot API with 30 endpoints, PostgreSQL, JWT login, and an MCP server with OAuth sign-in
- More than 500 backend tests

`Java` `Spring Boot` `React` `PostgreSQL` `Docker` `MCP`

### [Radio Signal Classifier](https://github.com/EC1819/radio-signal-classifier)

Recognizes 11 types of radio signals from raw samples, and says "uncertain" when it isn't sure.

- **56.3% accuracy across all noise levels and 87.9% on clear signals** (guessing gets 9.1%). Better features raised it from 50.0%, not a fancier model
- I also wrote logistic and softmax regression from scratch in NumPy to understand the math

`Python` `scikit-learn` `NumPy` `FastAPI`

### Tic-tac-toe, four times

I made the first one for my siblings and kept going: [terminal](https://github.com/EC1819/Tic-Tac-Toe) → [browser](https://github.com/EC1819/Web-Version-of-Tic-Tac-Toe) → [Ultimate, for my brother](https://github.com/EC1819/Ultimate-Tic-Tac-Toe) → [Ultimate in the browser](https://github.com/EC1819/web-ultimate-tic-tac-toe), with an AI that searches ahead for one second per move.

**[Play the latest one here](https://ec1819.github.io/web-ultimate-tic-tac-toe/)**

`Java` `JavaScript` `HTML/CSS`

## Tools I use

- **Languages:** Java, Python, JavaScript, SQL, C, C++
- **Machine learning:** PyTorch, scikit-learn, NumPy, pandas, Matplotlib
- **Web and backend:** Spring Boot, React, FastAPI, PostgreSQL, Flyway, Docker
- **Testing:** JUnit, Mockito, pytest

## Away from the keyboard

Bodybuilding, powerlifting, rock climbing, hiking and cooking.

**Say hi:** [LinkedIn](https://www.linkedin.com/in/emmanuel-canizales) · [canizales.e@northeastern.edu](mailto:canizales.e@northeastern.edu)
