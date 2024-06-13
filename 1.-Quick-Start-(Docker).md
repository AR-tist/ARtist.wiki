## Docker

Docker is a software platform that allows you to build, test, and deploy applications quickly. Docker packages software into standardized units called containers that have everything the software needs to run including libraries, system tools, code, and runtime. Using Docker, you can quickly deploy and scale applications into any environment and know your code will run.

### Used Computers

'iRASC0': A computer in the server room on the first floor.
An open external IP exists. 
GC_Free_WiFi (AI Building) Internal Network.

'Wdean': A computer in room 404.
Accessible only with internal network.
GC_Free_WiFi (AI Building) Internal Network.

![ARtistDockerpng](https://github.com/AR-tist/ARtist/assets/118040860/c65699b6-7c64-4ec2-8d7a-28639b2ad9e3)

### Frontend Webserver In Docker

**Dockerfile**

```
FROM nginx:latest

COPY ./nginx/nginx.conf /etc/nginx/nginx.conf

COPY ./nginx/sites-enabled /etc/nginx/sites-enabled/

RUN rm -rf /etc/nginx/conf.d/
COPY ./nginx/conf.d/ /etc/nginx/conf.d/


COPY ./build /home/build/

RUN chmod -R 777 /home/build

EXPOSE 80
```

## Backend FastAPI, Mongodb In Docker

**Dockerfile**

```
FROM tiangolo/uvicorn-gunicorn:python3.11

COPY ./python/ /python

WORKDIR /python/

RUN pip install -r ./requirements.txt --no-cache-dir

EXPOSE 80

WORKDIR /python/source

RUN mkdir -p /data

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "80"]
```