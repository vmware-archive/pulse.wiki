The technology stack for Pulse is organized around standards-oriented, best of breed solutions.

## Spring Boot

The API server for Pulse is built on top of [Spring Boot](https://projects.spring.io/spring-boot/), serving JSON that conforms to the [JSON API](http://jsonapi.org/) specification.

## React / Flux

The client for Pulse is built with [React](https://facebook.github.io/react/) components using the [Flux architecture](https://facebook.github.io/flux/) as implemented by [Redux](http://redux.js.org/). See [[Thinking in Redux]] for more information.

* [axios](https://github.com/mzabriskie/axios) for network communication
* [webpack](https://webpack.github.io/) for bundling script and style assets
