Assuming you have docker installed, here is how to get started with pyFF

# 1. Download a docker container
```
# docker pull leifj/pyff
```
# 2. Make some space
Create a directory (eg ~/pyff) and change into it
```
# mkdir $HOME/pyff
# chdir $HOME/pyff
```

# 3. Generate a signing key pair
```
# openssl genrsa 2048 > sign.key
# openssl req -x509 -sha256 -new -subj "/CN=Signer" -key sign.key -out sign.crt
```

# 4. create a pipeline
Create the file $HOME/pyff/mdx.fd with the following contents:
```
- when normalize:
    - xslt:
       stylesheet: tidy.xsl
    - break
- when edugain:
    - xslt:
       stylesheet: tidy.xsl
    - break
- when update:
    - load:
       - http://mds.edugain.org via edugain
    - select
- when request:
    - select
    - pipe:
        - when accept application/xml:
             - xslt:
                 stylesheet: tidy.xsl
             - first
             - finalize:
                cacheDuration: PT5H
                validUntil: P10D
             - sign:
                 key: sign.key
                 cert: sign.crt
             - emit application/xml
             - break
        - when accept application/json:
             - discojson
             - emit application/json
             - break
```
# 5. Start pyFF
```
# docker run -ti -v $HOME/pyff:/tmp/pyff -p 127.0.0.1:8080:8080
```

Point your browser to 127.0.0.1:8080 and enjoy! The pipeline you created creates a mirror copy of all of edugain for you to play around with.