## Downloading the image from dockerhub

The Docker image can be downloaded using the following command:
```
docker pull tronbioinformatics/easyfuse:1.3.3
```

## Preparation of references and input FASTQs

After getting the Docker image from the dockerhub registry, we have to prepare our reference files in order to run the pipeline. 
This can be done as follows:

```
# Download and extract reference archive which will then be mounted as volume in your container
wget ftp://h2935314.stratoserver.net/easyfuse_ref_v2.tar.gz
wget ftp://h2935314.stratoserver.net/easyfuse_ref_v2.tar.gz.md5

# Check MD5 sums for consistency
md5sum -c easyfuse_ref_v2.tar.gz.md5 easyfuse_ref_v2.tar.gz

tar xvfz easyfuse_ref_v2.tar.gz

# Create folder with input fastqs which will be mounted in your container
mkdir -p </path/to/data/input_fastqs/>
```
## Run EasyFuse for your input FASTQs

In the next step the EasyFuse pipeline will run with the mounted references as well as the mounted input FASTQ files.

```
docker run \
--name easyfuse_container \
-v </path/to/easyfuse_ref>:/ref \
-v </path/to/data>:/data \
--rm \
-it easyfuse:1.3.3 \
python /code/easyfuse-1.3.3/processing.py -i /data/input_fastqs/ -o /data/results/

```
