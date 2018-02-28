1. Build a docker container using "sudo docker build --no-cache -t komframework/executor-python ." command (you have to be in a root folder of your modified git repo)
2. Tag you image with a proper version: sudo docker tag <image_id> komframework/executor-python:<new_tag>
3. Login to docker hub: docker login --username=komframework
4. Push image: sudo docker push komframework/executor-python:<new_tag>