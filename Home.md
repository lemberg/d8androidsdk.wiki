# Introduction

Lemberg Drupal API is a library for native **Android** applications to communicate with **Drupal** web servers.

Currently library is [using google volley] and [gson] libraries for communication with server and object serialization/deserialization.

Main purpose of this library is to make communication with Drupal 8 - based servers as easy and intuitive as possible.

1. Synchronous and asynchronous requests
2. Flexible object serialization / deserialization
3. API can calculate object differences to perform patch requests
4. Simple entities request

[using google volley]:https://android.googlesource.com/platform/frameworks/volley
[gson]:https://code.google.com/p/google-gson/