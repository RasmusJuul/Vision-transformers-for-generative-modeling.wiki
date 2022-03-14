Welcome to the Vision-transformers-for-generative-modeling wiki!

How to run our training on HPC-cluster:
- Login to DTU HPC-cluster (https://www.hpc.dtu.dk/?page_id=2501)
- Git clone repo
- Change wkdir to git folder (`cd Vision-transformers-for-generative-modeling`)
- Create virtual environment
   - run `module load python3/3.9.10`
   - run `python3 -m venv "venv_name`
   - run `source venv_name/bin/activate`
   - run `pip install -r requirements.txt`
- Copy submit.sh and make necessary changes
- Submit job to cluster (https://www.hpc.dtu.dk/?page_id=1416)
   - bsub < submit_copy.sh