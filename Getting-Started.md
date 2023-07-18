
## Run full-stack ap in Docker as microservices
### Dependencies
- Docker & Docker Compose

### Running
- To run full-stack application  docker, at the root of this project folder run:
```bash
docker-compose up --build
```

### Apps will start on ports:
| App              | URL                                 |
|------------------|-------------------------------------|
| react_dashboard | [http://localhost:3000](http://localhost:3000) |
| wallet_server   | [http://localhost:5000](http://localhost:5000) |
| miner_1         | [http://localhost:5001](http://localhost:5001) |
| miner_2         | [http://localhost:5002](http://localhost:5002) |
| miner_3         | [http://localhost:5003](http://localhost:5003) |

**Note:** To run each apps separately, check for ReadMe files in each app folder:
- `react_dashboard/ReadMe.md`
- `wallet_server/ReadMe.md`
- `blockchain_server/Readme.md`

