# Training a Neural Network to play Tetris

Errick Lisk · ECE 5831

This project measures how well a neural network can play timed Marathon Tetris. Six agents played the same 30 new piece sequences until top-out. The fixed-rule agent had the highest mean score overall. Among the neural networks, the model trained on board quality had the highest mean score.

## Project files

- [Executed project notebook](final-project.ipynb)
- [Final IEEE report (Word)](report/Training%20a%20Neural%20Network%20to%20play%20Tetris.docx)
- [Narrated presentation slides](presentation/Errick%20Lisk%20FinaL%20presentation.pptx)
- [Dataset ZIP](dataset/marathon-dataset.zip)
- [Gameplay demo](demo.mp4) · score network initialized from board training, seed 21000
- [Google Drive submission folder](https://drive.google.com/drive/folders/1P7gJ3BndZvN7fVrbx4RFa0sT5xfYXuX2)

## Run the project

1. Extract the dataset ZIP to a separate working folder. From that folder, use a Python 3.12 environment and run `python -m pip install -r requirements.txt`.
2. Select that Python environment in Jupyter or VS Code. Open `final-project.ipynb` from the repository root and run all cells. The notebook opens the dataset ZIP automatically, replays a saved model, and rebuilds the results table and figure.
3. To play the simulator, run `python src/play.py` from the extracted folder. To replay the demo with the same model and seed, run `python src/play.py --mode dqn --model models/marathon_points/dqn.npz --seed 21000`. The extracted `README.md` documents the training data and the commands to reproduce the full experiment.
