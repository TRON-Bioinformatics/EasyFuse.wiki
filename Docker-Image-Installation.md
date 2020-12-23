# Downloading/Extracting the image:

The Docker image can be downloaded using the following command with the following credentials:

Link: https://seafile.rlp.net/f/f2801a52021c4b7b9e58/?dl=1

Password: kMSfxZmN

# Creating the docker image:

```bash
docker build \
--build-arg http_proxy=http://192.168.171.222:8888/ \
--build-arg https_proxy=http://192.168.171.222:8888/ \
--build-arg ftp_proxy=http://192.168.171.222:8888/ \
--rm \
-t <image_name>:latest \
.
```

Note: Replace the environment variables with your own if necessary.

# Creating a container from the image and start an interactive session

```bash
docker run \
--env http_proxy=http://192.168.171.222:8888/ \
--env https_proxy=http://192.168.171.222:8888/ \
--env ftp_proxy=http://192.168.171.222:8888/ \
--name <container_name> \
-it <image_name> \
bash
```

# Enter already running container interactively

```bash
docker exec -it <container_name> bash
```

Note: Replace the necessary proxy environment variables by your own.

# Generating the references

```bash
python3 /code/easyfuse-1.3.3/misc/generate_references.py --output /references/
```

# Running test sample

```bash
python /code/easyfuse-1.3.3/processing.py --input /code/easyfuse-1.3.3/test_case/*.fastq.gz --output /results/
```

# Running your samples

```bash
# from outside the container
docker cp /path/to/fastqs/ <container_name>:/input_samples/
# then run pipeline as above
```

# Extracting the results from your container

```bash
# from outside the container
docker cp <container_name>:/path/to/results/ /result_folder/
```

```bash
# Upload your container to the CGC Cloud
docker login cgc-images.sbgenomics.com
# Enter your login name and authentication token
docker commit <container_id> cgc-images.sbgenomics.com/patrick_sorn/easyfuse:latest
docker push cgc-images.sbgenomics.com/patrick_sorn/easyfuse:latest
```

