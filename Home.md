# How to run project?

## Requirements

- [Node.js(**v16.17.1**)](https://nodejs.org/en/)
- [Yarn(**v1.22.19**)](https://yarnpkg.com/)
- [PostgresSQL(**LTS**)](https://www.postgresql.org/download/)

### Optional

- [Docker](https://docs.docker.com/engine/install/)
- [Postman](https://www.postman.com/)
  - `Header Authorization`: 3b93157d4096c56fd6e96570b6016b87f6443202
  - `Ghibli API Collection`: https://www.getpostman.com/collections/3b71f28201b9744b6bd7

## Environment variables
Please create the `.env` file in root folder of project

### Using Docker
```
NODE_ENV="development"
PORT=4000
DATABASE_URL="postgresql://postgres:postgres@172.18.0.3:5432/project_development"
DB_PORT=5432
DB_USERNAME="postgres"
DB_PASSWORD="postgres"
DB_DATABASE_NAME="project_development"
CRYPTO_PASSWORD="3zTvzr3p67VC61jmV54rIYu1545x4TlY"
MASTER_KEY="eJwFwcFOwzAMANBviZxTJB+c2Il7q7ZdKGWlbGzqKaKbWihTGYzR3+e9knQFqTI7dB5Hz1FCIacPZ8LdF9S4Ldrwa8wymrt7YcJ60xxlQU25g7+068McmjU6GKw3xMr5RI/gIzz3sorqiA3rTRvGs9JUu9bo6NCifRImwQLVwnhRzSml48OeQecSbPiZM+8OSHotaeFNjgXE6/snyVCj+Sa8nvELJnFyFoC07Muh7LQs4jZRf1vnSLZqJxdu/tLmrj+JrUzwYjmxKV4Rwecgb0gY0z8TjUCv 95f22549aea0fce95f8ae60e7e03c4b58d7a2948bb23c047d3dc07ee1eaba982"
GHIBLI_API_URL="https://ghibliapi.herokuapp.com"
```

### Manually
```
NODE_ENV="development"
PORT=4000
DATABASE_URL="postgresql://postgres:postgres@{IP_POSTGRES}:{PORT_POSTGRES}/project_development"
DB_PORT={PORT_POSTGRES}
DB_USERNAME={USERNAME_POSTGRES}
DB_PASSWORD={PASSWORD_POSTGRES}
DB_DATABASE_NAME="project_development"
CRYPTO_PASSWORD="3zTvzr3p67VC61jmV54rIYu1545x4TlY"
MASTER_KEY="eJwFwcFOwzAMANBviZxTJB+c2Il7q7ZdKGWlbGzqKaKbWihTGYzR3+e9knQFqTI7dB5Hz1FCIacPZ8LdF9S4Ldrwa8wymrt7YcJ60xxlQU25g7+068McmjU6GKw3xMr5RI/gIzz3sorqiA3rTRvGs9JUu9bo6NCifRImwQLVwnhRzSml48OeQecSbPiZM+8OSHotaeFNjgXE6/snyVCj+Sa8nvELJnFyFoC07Muh7LQs4jZRf1vnSLZqJxdu/tLmrj+JrUzwYjmxKV4Rwecgb0gY0z8TjUCv 95f22549aea0fce95f8ae60e7e03c4b58d7a2948bb23c047d3dc07ee1eaba982"
GHIBLI_API_URL="https://ghibliapi.herokuapp.com"
```

## Using Docker
You can use the MakeFile to run the necessary commands more quickly

- Run commands in terminal:
  1. `yarn install`
  2. `make database`
  3. `yarn prisma db push`
  4. `make up`

## Manually

- Run commands in terminal:
  1. `yarn install`
  2. `yarn prisma db push` (Your **PostgresSQL** must be running)
  3. `yarn start:debug`

# Help

## Import collection in Postman

First get link: https://www.getpostman.com/collections/3b71f28201b9744b6bd7, then follow the steps in the following pictures:
![image](https://user-images.githubusercontent.com/18668695/201290461-2c20699e-89c6-42d2-9775-e20d5e3c77bb.png)
![image](https://user-images.githubusercontent.com/18668695/201290860-dcddfa42-51a5-4d2c-8a03-2b265e8b9517.png)
![image](https://user-images.githubusercontent.com/18668695/201290934-9d40a99c-ec0a-4abb-a8a3-f5428370521a.png)

