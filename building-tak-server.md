# Build tak-server on Ubuntu 22.04

The tak-server build works on Ubuntu 22.04 via the following command:

```
cd Server/src
./gradlew clean bootWar bootJar
```
![image](https://user-images.githubusercontent.com/10785153/212549462-87f26f36-3044-4d84-9e63-f9e9f144b95b.png)

![image](https://user-images.githubusercontent.com/10785153/212549544-834192b2-ce1f-4e56-8890-9c1b3bf364bd.png)

# Build tak-server Docker

## Troubleshooting

On Ubuntu 22.04 x86 the docker build _appears_ to be working:

![image](https://user-images.githubusercontent.com/10785153/212549136-e2ddeb7c-dd3c-491d-a853-8af051ada21b.png)

However, the docker image does not appear on my machine:

![image](https://user-images.githubusercontent.com/10785153/212549254-0d27ea4c-74f8-4872-a34c-bb4bdbe6607a.png)

# Running tak-server

