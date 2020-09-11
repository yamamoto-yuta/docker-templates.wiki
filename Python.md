# Python

Python images

# Usage

```
$ docker-compose up -d --build
$ docker exec -it <CONTAINER_ID> bash
```

# Image list

| Image name | Python Ver. | Work Dir. | Commands | Libraries | Extensions |
|---|---|---|---|---|---|
| base | 3.7.8 | `/home` | git <br> vim |  |  |
| jupyter-lab/jl-base | 3.7.8 | `/home` | git <br> vim | jupyterlab |  |
| jupyter-lab/jl-extensions | 3.7.8 | `/home` | git <br> vim | jupyterlab |  |
| jupyter-lab/jl-custom | 3.7.8 | `/home` | git <br> vim | jupyterlab <br> numpy <br> pandas <br> tqdm | @jupyter-widgets/jupyterlab-manager <br> @lckr/jupyterlab_variableinspector <br> @jupyterlab/toc |
