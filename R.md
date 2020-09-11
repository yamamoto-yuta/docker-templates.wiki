# About

R images

# Usage


## R Studio

1. Build & up
```
$ docker-compose up -d --build
```

2. Access to `https:localhost:<PORT_NUM(8787)>`
3. Input username(`rstudio`) and password(`pass`)

## Jupyter Lab

1. Build & up & exec
```
$ docker-compose up -d --build
$ docker exec -it <CONTAINER_ID> bash
```

2. Check jupyter notebook token and paste token
```
$ jupyter notebook list
```

# Image list

| Image name | Work Dir. | Packages |
|---|---|---|
| r-studio/rs-base | `/home/rstudio/workspace` |  |
| r-studio/rs-ts | `/home/rstudio/workspace` | xts <br> forecast <br> urca <br> tseries <br> ggplot2 <br> ggfortify |
| jupyter-lab/jl-base | `/home/rstudio/workspace` |  |
| jupyter-lab/jl-ts | `/home/rstudio/workspace` | xts <br> forecast <br> urca <br> tseries <br> ggplot2 <br> ggfortify |

