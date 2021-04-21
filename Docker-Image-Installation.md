## Downloading the image from dockerhub

The Docker image can be downloaded using the following command:
```
docker pull tronbioinformatics/easyfuse:1.3.3
```

## Preparation of references and input FASTQs

```
# Download references which will then be mounted as volume in your container
wget ftp://h2935314.stratoserver.net/easyfuse_ref.tar.gz -P <path/to/ref>

# Create folder with input fastqs which will be mounted in your container
mkdir -p </path/to/data/input_fastqs/>
```
## Run EasyFuse for your input FASTQs

In the next step the EasyFuse pipeline will run with the mounted references as well as the mounted input FASTQ files.

```
docker run \
--name easyfuse_container \
-v </path/to/ref>:/ref \
-v </path/to/data>:/data \
--rm \
-it easyfuse:1.3.3 \
python /code/easyfuse-1.3.3/processing.py -i /data/input_fastqs/ -o /data/results/

```
