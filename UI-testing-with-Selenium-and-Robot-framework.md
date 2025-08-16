# UI testing with Selenium and Robot framework
* [Selenium Grid](https://github.com/SeleniumHQ/docker-selenium)
* [Robot framework](https://robotframework.org/)
   * Required [Python](https://www.python.org/)


## 1. Create Selenium Grid with Docker compose
```
services:

  selenium-hub:
    image: selenium/hub:4.21.0
    ports:
      - "4442:4442"
      - "4443:4443"
      - "4444:4444"
  chrome:
    image: selenium/node-chrome
    environment:
      - SE_EVENT_BUS_HOST=selenium-hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
```

Run
```
$docker compose up -d selenium-hub
$docker compose up -d chrome
```

Access to selenium grid ui
* http://localhost:4444/ui/



## 2. Create test case with Robot framework

File `demo_success.robot`
```
*** Settings ***
Library    SeleniumLibrary
Test Teardown    Close All Browsers

*** Variables ***
${URL}    http://web:8080
${SELENIUM_URL}    http://selenium-hub:4444/wd/hub

*** Test Cases ***
Check Welcome Page
    Open Browser    ${URL}    chrome   remote_url=${SELENIUM_URL}
    Maximize Browser Window
    Wait Until Element Contains    xpath=/html/body/div/main/div/h1    Welcome

Check Forecast Data
    Open Browser    ${URL}    chrome   remote_url=${SELENIUM_URL}
    Maximize Browser Window
    Wait Until Element Contains    xpath=//div/div/ul/li[2]/a    Weather Forecast
    Click Element    xpath=//div/div/ul/li[2]/a
    Wait Until Element Contains    xpath=/html/body/div/main/div/h1    Weather Forecast
```


## 3. Run test with Docker compose

Create file `Dockerfile` in folder `web-ui-test/`
```
FROM python:3.13
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
```

Create file `requirements.txt`
```
robotframework
robotframework-seleniumlibrary
```


Update file `docker-compose.yml`
```
services:

  web-ui-test:
    build:
      context: ./web-ui-test
      dockerfile: Dockerfile
    volumes:
      - ./web-ui-test/reports/:/app/results
    depends_on:
      - selenium-hub
      - chrome
    environment:
      - SELENIUM_URL=http://selenium-hub:4444/wd/hub
    command: robot --outputdir /app/results /app/*.robot
```

Run test
```
$docker compose up web-ui-test --build
```