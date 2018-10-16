Kehitysympäristön saa dockeriin seuraavalla tiedostolla projektin hakemistossa. Vaatii toki kaksi tiedostoa app.py ja requirements.txt, jotta saa ajettua kokeeksi.

```Dockerfile
FROM ev3dev/ev3dev-stretch-ev3-generic
RUN apt-get update && apt-get -qq -y install python3-pip
ADD requirements.txt /app/
WORKDIR /app
RUN pip3 install --trusted-host pypi.python.org -r requirements.txt

COPY . /app

ENV PYTHONIOENCODING=utf8

CMD ["python3", "app.py"]
```

Huom. tutkimalla kyhätty, joten jos jokin parempi keino cachetuksen yms kanssa.