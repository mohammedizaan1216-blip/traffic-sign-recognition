CSCI 3350 — Traffic Sign Recognition for Autonomous Vehicles
Mohammed Izaan | Instructor: Xin Yang | Fall 2026

STATUS
The implementation is prepared and was smoke-tested using a small, artificial
fixture (not the benchmark). The actual GTSRB dataset could not be downloaded
in the development environment; no experimental scores are included. The PDF
and slides included here are explicitly labeled DRAFTS. Do not submit those
versions. Running the notebook on the real dataset will replace them with
results-based versions. Confirm GTSRB was not used in your class.

1. Download the dataset (Kaggle):
   https://www.kaggle.com/datasets/meowmeowmeowmeowmeow/gtsrb-german-traffic-sign
   Official source: https://benchmark.ini.rub.de/
2. Upload this project ZIP to JupyterHub and extract it in a terminal:
      unzip TrafficSignProject.zip
      cd TrafficSignProject
   Upload the Kaggle archive (usually archive.zip) inside TrafficSignProject.
   Extract the archive:
      unzip archive.zip -d dataset
   Make sure Train.csv, Test.csv and their image folders are in dataset/.
   If JupyterHub cannot accept the ZIP, extract the dataset on your computer
   and transfer it by a method supported by your university.
3. Open FinalProject.ipynb in JupyterHub. If dependencies are missing, run
   this in a separate notebook cell (restart the kernel after installing):
      %pip install numpy pandas matplotlib pillow scikit-image scikit-learn python-pptx
   Select Kernel > Restart Kernel and Run All Cells, or Run > Run All Cells.
   The notebook trains KNN, Random Forest and SVM on 43 classes; uses five
   track-stratified folds, up to eight frames per training track, and the
   full readable official test set. CPU runtime depends on the machine.
4. Read the printed results and inspect the graphs. Check that the data counts
   and fold sizes are reasonable, and that the last cell runs successfully.
   The final cell runs build_deliverables.py, replacing draft files and
   producing OverleafReport.zip with the LaTeX source and actual figures.
   If the last cell fails after training, you can rerun only that cell.
5. In Overleaf, select New Project > Upload Project > OverleafReport.zip.
   Open FinalReport.tex, set it as main document if needed, and Recompile.
   Read the report, check page count and add your own interpretation of results.
   Download the final PDF from Overleaf as FinalReport.pdf.
6. Open FinalPresentation.pptx, inspect and practice the speaker notes.
   Ensure no DRAFT markers or pending values remain after running the notebook.
7. Submit the executed FinalProject.ipynb, the Kaggle dataset link (or dataset),
   the PDF downloaded from Overleaf, and FinalPresentation.pptx. The instructor
   lists presentations on December 9 and final submission December 10, 2026.
   The report and slides are starting material; verify the work, understand it,
   and disclose AI assistance as required by your course policy.

Files generated in results/:
  cv_folds.csv, cv_mean.csv, cv_std.csv, test_metrics.csv, class reports,
  confusion matrices, errors.csv, summary.json, and PNG figures.
