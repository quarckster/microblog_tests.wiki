# Prerequisites

* https://github.com/quarckster/microblog
* https://github.com/quarckster/microblog_tests
* Python 3
* Docker

# Setup

## Install and run a sample web application

1. Clone repo with the sample webapp `git clone https://github.com/quarckster/microblog`
2. Build a docker image `cd microblog && docker build -t microblog:latest .`
3. Run the webapp `docker run --name microblog -p 8000:5000 --rm microblog:latest`

