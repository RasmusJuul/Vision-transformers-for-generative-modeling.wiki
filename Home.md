Welcome to the Vision-transformers-for-generative-modeling wiki!

How to run our training on HPC-cluster:

**Setup**
- Login to DTU HPC-cluster (https://www.hpc.dtu.dk/?page_id=2501)
- Git clone repo
- Change wkdir to git folder (`cd Vision-transformers-for-generative-modeling`)
- Create virtual environment
   - run `module load python3/3.9.10`
   - run `python3 -m venv "venv_name`
   - run `source venv_name/bin/activate`
   - run `pip install -r requirements.txt -f https://download.pytorch.org/whl/cu113/torch_stable.html`

**Submitting the job**
- Copy submit.sh and make necessary changes (submit_gpuv100.sh if you wanna run on gpu)
- Submit job to cluster (https://www.hpc.dtu.dk/?page_id=1416)
   - `bsub < submit_copy.sh`