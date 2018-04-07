# System Structure
System is structured into 2 parts: frontend and backend
### Frontend Server: 
* React/Redux: detail description can be found [here](https://github.com/rahafrouz/SLIPPS/wiki/Frontend-App-Architecture)

### Backend Server:
An api server is built to serve requests from frontend server, backboned by PostgreSQL as database management and ElasticSearch for indexing and searching. 
* Language: Python in combination with the following libs/frameworks
  * [Django-admin](https://docs.djangoproject.com/en/2.0/ref/contrib/admin/)
    * One of the most powerful parts of Django is the automatic admin interface. It reads metadata from your models to provide a quick, model-centric interface where trusted users can manage content on your site. We use this framework to build SLIPPS admin interface.
  * [Django Rest Framework](http://www.django-rest-framework.org/)
    * Django REST framework is a powerful and flexible toolkit for building Web APIs.
  * [elasticsearch-dsl](http://elasticsearch-dsl.readthedocs.io/en/latest/search_dsl.html)
    * Elasticsearch DSL  is a high-level library whose aim is to help with writing and running queries against Elasticsearch. It is built on top of the official low-level client (elasticsearch-py).
* More details on how to develop can be found here: [SLIPPS Backend App Architecture](https://github.com/rahafrouz/SLIPPS/wiki/SLIPPS-Backend-App-Architecture)