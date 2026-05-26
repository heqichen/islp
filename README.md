pip install jupyter
pip install ISLP

source: https://github.com/intro-stat-learning/ISLP_labs


tmux new-session -s "Jupyter" ". /home/heqichen/workspace/isl/venv/bin/activate && jupyter notebook --ip=0.0.0.0 --port=8888 --no-browser --NotebookApp.token='' --NotebookApp.password=''"

