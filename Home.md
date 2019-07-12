# Auth0FlaskPortal
Auth0-integrated Flask Portal that hosts child Flask applications with implicit Auth0 support

# Introduction

Auth0 (www.auth0.com)is a commercial Authentication SaaS (Software-as-a-service). Auth0FlaskPortal integrates Auth0 and its Authorization Extension to support multiple levels of access control during the Flask-based website development stages allowing the Flask web-app developer to focus on the core function without worrying about the security or business logic.

# What this can do
1. Hosting multiple Flask-based web applications via dispatching by a path on the URL.
2. Depending on the location of the child Flask application code (eg. `/apps/stable.`, `/apps/ea/`, `/apps/devel/`), access to each application is protected by the global Auth0 setup without adding extra code or a decorator to the endpoints.
3. Supports Websocket (https://flask-socketio.readthedocs.io/en/latest/)
4. Automatically detects all the available child Flask apps and adds to the Application Dispatcher (http://flask.pocoo.org/docs/0.12/patterns/appdispatch) based on Werkzeug middleware (https://werkzeug.palletsprojects.com/en/0.15.x/middleware/dispatcher/ ) (Note: Minimal code change to the Flask app is needed. See below)


# 