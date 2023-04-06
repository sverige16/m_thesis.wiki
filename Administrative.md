| Date | Work Done | Number of hours|
| ------------- | ------------- |------- |
| Oct 31st 2022| Onboarding. Got set up with computer, internet/ keycard access. Spent time reading on Tians project and answering questions for Carolina Wälhby. Went to MMM| 8|
| Nov 1st 2022| Got registered for 45 HP course. Read about Cell Painting, image based profiling and Morgon Fingerprints using articles in Tian's paper. Got access to GitHub| 8 |
| Nov 2nd 2022| Continued reading on PLAID (way to organize plates to minimize plate effects), CLUE (where data is coming from) and EffectiveNets. Read through Tian's code and looked at transcriptomics data sent to me by Phil. |8 |
| Nov 3rd 2022| Got into Google Groups, worked on initial presentation explaining what the first part of the project is about, investigated the compound data set available to me, sent questions regarding cloning and access to Phil. | 8|
| Nov 4th 2022| Introduction to conformal prediction, transfer learning papers. Worked on powerpoint showing graphical representation of what I am going to be doing. Need to finish that| 8|
| Nov 6th 2022| Worked on presentation, last part where I go through assessment left. Ask about card access during the weekend|2|
| Nov 7th 2022| MMM, Meeting with Phil discussing access to various documents, how to clone. Trying to recreate Tian's results. Finished presentation for my project. Continue to try to recreate Tian's project, ask about access to images and access to cloning and pushing to Ola. If it goes well, start reorganizing with Pytorch.|8|
| Nov 8th 2022| Fixed being able to access GitHub access. Read paper Morphology and Gene Expession from Carpenter-Singh. Looked into LINCS data, with the plan to look into Transcriptomics data tomorrow. Meeting with Phil were he explained a bit what was going on with Tian's code. |8|
| Nov 9th 2022 | Read about LINCS data. What it is and how to access it. Also continued reading paper on Morphology and Gene expression as well as Phil's "Is Brightfield enough?" May be able to include that as another part of the joint model. |8|
| Nov 10th 2022| Reading through Tian's code and trying to understand how it works. Getting used to Tensorflow environment and some of the functions used to scale pictures, load up pictures, batches etc.  |8|
| Nov 11th 2022| Created function that creates a npy matrix with links to images converted to binary. But it looks like Tian created a super large matrix that may not be ideal. Waiting to hear back in order to continue to understand code. Looking at Pytorch introduction to get better idea of how to work in that environment. Goals for weekend: look at pytorch beginner series, add myself to the website, read learning representations for image-based profiling for perturbations.|8|
| Nov 14th 2022| Created dictionaires with labels and partitions. Finished looking at Pytorch meeting. Started implementing Pytorch and data generators. Tried to find out how to access images. Tomorrow, implement using pytorch set-up for images|8|
| Nov 15th 2022| Trying to recreate the image-based portion of the model in Pytorch. Difficulties with the implementing Effectivenet and then understanding how Tian flattened. Will continue to work on this tomorrow |8|
| Nov 16th 2022| Worked on understanding PyTorch at a deeper level and tried to get EffectiveNet final to come off and add the levels that Tian did. |8|
| Nov 17th 2022| Worked on understanding PyTorch at a deeper level by reading a book on PyTorch. Need to continue working on this.  |8|
| Nov 26th  2022| Worked on writing project plan 2.0  |3.5|
| Nov 27th 2022| Worked on writing project plan 2.0  |2|
| Nov 28th 2022| Worked on writing project plan 2.0 and prepared for presentation today.  |11|
| Nov 29th 2022| Finished writing project plan 2.0. Sent it off to Phil to get feedback.  |9|
| Nov 30th 2022| Fixed feedback from project plan. Worked on reading PyTorch introduction book |8|
| Dec 1st 2022| Finishing reviewing PyTorch coding book. |8|
| Dec 2nd 2022| Worked on getting the image representation to work in PyTorch. Made headway in getting training to occur, but loss keeps going up. Fix this. Also need to make it look nice. Also, shuffling of the indices works as well. Biggest goal is understanding why loss is increasing.|10|
| Dec 4st 2022| Wrote to Lena about waiting for a response from C. Wählby. Listened to lectures discussing accessing LINCS data |2|
| Dec 5th 2022| Wrote to Carolina and reminded her to give feedback. Write back tomorrow answering her questions. Continued working on image pipeline, functioning validation and training loop. Need to assess growing or shrinking loss over x number of epochs. Looked at videos on LINCS data|9.5|
| Dec 6th 2022| Fixed detailed project plan from feedback given by Carolina. Added one_hot_encoding and accuracy visualization. Testing why loss is so low and and improving so slowly. Batch numbers also seem suspect. Not happy about constructs either|8.5|
| Dec 7th 2022| Discussion on GPUs and why it wasn't working on my computer. Fixed now. Applying t_mux so that I can run things overnight. Started working on the chemical model. |9|
| Dec 8th 2022| T_mux run didn't work overnight. Went down in the number of workers, seems to have be working but has already taken more than 9 hrs. Maybe too many epochs? Looked at Ovidiu's half time presentation. Got VS Code up and running on my local computer and connected to the server via a pod. Finished taking notes on the relevant LINCS data tutorial.  |8|
| Dec 9th 2022| Definitely a functioning model for Chemical structure, almost a little too good. Worried that I might have messed up something up. Fixed both models so that they can be run as python scripts, and added so that I save the model with lowest Validation loss. Increased batch size to get a better average, hopefully smooth out the variation.  |8.5|
| Dec 11th 2022| Fixed up chemical structure .py document to save model, produce graphs that are relevant to analyzing performance. Continue tomorrow with fixing work on image model, understanding why chemical structure model is so high, and combining the two models into one. |2.5|
| Dec 12th 2022| Worked on incorporating classification_report and confusion matrix, produced automatically from the test set. Also worked on Jupyter notebook that can automatically load the latest graphs, reports being produced. Not complete though |8|
| Dec 13th 2022| Updated paths for my directories to make it easier to follow. Jupyter notebooks now work though. Need to think of a clever way to not use potential test data to (manual.seed is a short term option for generators) to train global model. Worked on combining the two models into one, generators functioning, completing it tomorrow hoepfully. |10|
| Dec 14th 2022| Having functional joint model. Did massive clean up and converted certain code blocks into functions. Now need to optimize models in order to replicate the results Tian got.|8|
| Dec 15th 2022| Working on combining the two models. Talked to Phil about understanding why my models were different from Tian's. Nothing super obvious, but got some ideas to test. |5|
| Dec 16/17th 2022| Troubleshooting trying to figure out why my results for the Chemical Structure model are so different to Tian results. Successfully found it by eliminating repetitive elements in the total database (from 12000 to 235) and putting model into eval() mode for training. |5|
| Dec 18th 2022| Finished up fixing the chemical structure model. Reading some of the papers related to transcriptomics and looking at what type of models they used. |5|
| Dec 19th 2022| Looked at the type of transcriptomics data that I could incorporate into my model. Spent unsuccessful time trying to figure out why my joint model has such a high validation score. Needs to be finished before working on transcriptomics part. Successfully got extra space to store my eventual transcriptomics data. |8.5|
| Dec 20th 2022| Worked on fixing the index problem that resulted in the sharing of validation and test data with the training data. Ran the models to completion to see overall performance. Performance of CStructure better compared to previous, could compare to previous to see if its because of the extra layer. Started downloading transcriptomics data to scratch disk and figuring out how to parse the data from that. |8|
| Dec 21th 2022| Working on mining the meta data of the Transcriptomics data to assess if we have enough data for transcriptomics data with correct dosage to perform the experiments that we wanted to do after a meeting with Phil. It didn't look promising. Meta data analysis almost completed, need to finish up to see number of compounds for each of the MoAs.|8|
| Jan 4th 2023| Cleaned up the mining of the meta data for the clue transcriptomics data. Finished except for checking for enantiomers. Started looking at Kaggle Models for MoA prediction, looking further into that tomorrow.|7|
| Jan 5th 2023| Added investigation into enantiomers and did some data exploration related to number of transcriptomes related to different cell lines and dosages.|8.25|
| Jan 6th 2023| Created functions to more easily mine number of transcriptomes/compounds per MoA class. Created powerpoint summarizing what LINCS data is and why it is useful|7.75|
| Jan 9th 2023| Read articles on Proteomics data and where we could get more CP and gene expression data (Sick) |5|
| Jan 10th 2023| Looked up different types of proteomics data available and presented number of transcriptomics data we have for our compounds. Presented into to Phil. |5|
| Jan 11th 2023| Sent mejl to Proteomics paper asking for better meta data. Meeting with Jordi and Ola and Phil discussing next steps since we don't have enough profiles for the cell line. Looking into winning Kaggle solutions. Very difficult, but created a plan to go forward to first test differences between cell lines and gene expression profiles and then implement one of easier single model solutions|7|
| Jan 12th 2023| Worked on making extracting GCTX profiles by working on an example provided by CMAP. Received an email response from Steven Gygi, did not have proper meta_data. Writing back tomorrow. |9|
| Jan 13th 2023| Looked at correlation measurements of various transcriptomic profiles across cell lines. Then created a function that perform it for many different MoAs. Stuck with what to do with info, such as thresholding etc. Now looking at 2nd place Kaggle competition winner adapted by Carpenter group. Need to SSH entire repository and then try to understand/get individual models to work.|8|
| Jan 16th 2023| Working on a creating functional KNN for my transcriptomics data. Completed data splitting, but may want to skip the second split in favor of 5 cross-fold validation. Need to finishing working on torch.dataset. |8|
| Jan 17th 2023| Continued working on a creating functional KNN for my transcriptomics data. Torch.dataset and data_loader is ready to be used, but KNN is a work in progress still |8|
| Jan 18th 2023| Switched from KNN to random forest because it was easier to implement. The performance was quite bad for 10 classes. Implemented variance threshold, want to test only 2 classes first and then start on the Pytorch models |8|
| Jan 19th 2023| Finished implementing battery of tests on KNN, adaboost, gradient boosting etc. Also made functional .py for battery and for splitting. |6|
| Jan 23th 2023| MMM. Finished commenting all of the code. Spent a large portion of my time trying to figure out why my Github hasn't been updated the last two weeks. I am now six commits ahead because a large file (the pickle of the random forest) was too large for Github to handle. Attempts to remove have failed. Spent time learning about github rebasing/committing etc. Need to continue tomorrow morning, then spent 2 hours on using VS code debugging.|9|
| Jan 24th 2023| I now have 3 different repositories that are hosting my various programs. m_thesis has two branches, one with my updated files from this date and the other with the drawio graphs that I have made. The second was the public repository Tomics-Chem-CP (which I have now made private. It has updated commits, but I accidentally placed a very large file in there. All attempts to remove it from my commit history failed, despite many hours of trying. It is therefor 2 weeks behind this date. Finally, there is a private repository called Tomic-Chem-CP-Prot-MoA which is where I will be continuing to work on the project. I spent all day understanding GitHub and making this possible. The container also did not work, but it is now fixed. Will now work on implementing simple NN|8|
| Jan 25th 2023| Took time to dubbelcheck that my Github is working. Then spent time understanding how breakpoints in VSCode work. It was an old software problem that made it not show up before. Then worked on implementing simple ML taken from complementarity. Mostly finished, just have to test my way forward now to see it function.|8|
| Jan 26th 2023| Functional SimpleNN. Performance still not good. Working on implementing ResNet and Tabnet, and perhaps after that normalization and variance thresholding. Tomorrow going to work on implementing all three compounds together.|8|
| Jan 27th 2023| Functioning tabnet and 1D CNN. Performance still not good. Next steps is implementing weighting, voting of both simpler models and more complex. Try to finish this during the weekend.|5|
| Jan 30th 2023| MMM. Helped Ola with his challenge relating to figuring out how to use CRISPR induced gene knockout in his grant writing. Didn't really work out. Also implemented an ensemble method that is functional, but does not increase accuracy. Tomorrow, going to work on implementing with Simple NN, 1D CNN and tabnet|8|
| Jan 31th 2023| Implemented mode,s with Simple NN, 1D CNN and tabnet together and weighted arbitrarily. Did not help performance. Tomorrow implementing individual models given pre-split to see if Simple NN could add something to the performance.|7|
| Feb 1st 2023| Creating a csv that is associated with a compound and where a compound name and plate id can get me the correct path. Need to do this because I am not using one of the 10 MoAs that Tian has used. Signed for a systems biology/-omics course next week.|7.5|
| Feb 2nd 2023| Wrote to Carolina Wälhby about time for my MSc thesis presentation, signed up for halftime presentation. Wrote on my half time presentation results|9|
| Feb 3rd 2023| Fixed function that allows me to create paths for all of the pictures of a single site in a single row. Tidied up data folder with READMEs|9|
| Feb 5th 2023| Worked on my half-time presentation, primarily focusing on creating figures using biorender|3|
| Feb 6th 2023| Worked on doing a script that could take csv files where the files have already been split into train and test. Also, have everything organized with final presentation except for me being an opponent to somebody.|7|
| Feb 7th 2023| Finished Chemical strcuture that takes files that have already been split. I have CP as well that essentially works, but don't have a GPU available so can't run it. Also adapted the dmso from Phil to process mine, but takes a long time without a GPU. |9|
| Feb 8-10th 2023| Attended course on Omics Integration and Systems Biology for three days. Learned many things to try that I could try in order to improve my transcriptomic model. Plan was created to do this. Also had half-time report with examiner and project coordinator. Went well, probably a bit too long. Have to email them with an update if I decide to move away from the transcriptomics data. |26|
| Feb 13th 2023|MMM. Fixed so that PCA and UMAP worked. Realized that I had shuffled my two groups, making it impossible to separate them. Now have proved that some separation can occur, especailly two classes, but still not great. A lot of difficulty with updating my pipeline.|8.5|
| Feb 14th 2023| Fixed so that neptune.ai can keep track of hyperparameters and images. Also fixed so that I can run machine learning models to do predictions now with correct association between features and labels.|8|
| Feb 15th 2023| Fixed so that neptune.ai can keep track of hyperparameters and images when I am testing different hyperparameters in the ML_battery. Running predictions smoothly now, with much better results than previously. Keeping track of classification info as well as produces saved confusion matrix. Need to fix the 1D CNN and SimpleNN as well and see how their performance is.|8|
| Feb 17th 2023| Neptuna.ai can keep track of hyperparameters in my 1D CNN and Simple NN. Experimented with using Optuna.ai to do hyperparameter optimization, and it worked quite well. Now need to do with all relevant algorithms for optimization. Hopefully should be done completely by wednesday. Then can integrate and work on joint models.|8|
| Feb 20th 2023| MMM. Neptune.ai and Optuna.ai is up and running. Should be done with hyperparameterizing everything for 2 classes, except for tabnet, which keeps failing when I try to optimize. Worked on final report and summarizing what I have been doing with the transcriptomics part so far. Also added README files.|8.5|
| Feb 21st 2023| Finished Optuna.ai for 1DCNN and simpleNN, including testing different numbers of layers for SimpleNN. Also, fixed it so that I will have all the specs necessary to normalize images, and fixed the script using EffectiveNet so that I can simply run it once I have dmso specs. Sent all 1DCNN, simpleNN, and rest of pre-processing testing to be done overnight. |8.5|
| Feb 22nd 2023| Fixed stratified k fold for splitting 5 times. Finished running optuna for simpleNN and 1DCNN as well as optuna for different preprocessing and hyperparameters for 2 classes.|9|
| Feb 23rd 2023| Tried to fix getting DMSO stats. For some reason just suddenly gets killed. Implemented a 5 way split, need to convert into python when it works for all compounds. Then need to implement a script that allows it run all 5 get answers.  |8.5|
| Feb 24th 2023| Finished adding early stopping to 1DCNN and SimpleNN. Completed 5 way splitting document, but ML_battery not ready to handle yet. Fixed dmso problem by keeping track of mean and std continuously. Have not finished the 5 way splitting that also records what we get every time we do that. Can work on debugging code for images once that csv has been produced.|7.5|
| Feb 25th 2023| Fixing and sending models to run to make I use that time during the weekennd |2|
| Feb 28th 2023| Sick |2|
| Feb 29th 2023| Worked on getting my cell painting to work with normalization, and to get my cell painting to work. Sent models to train overnight. |8.5|
| March 1st 2023| Talked to Phil about next steps, and it seems pretty clear. Fixed it so that my Tomics models works and that they save to Neptune.ai, as well as my Cell Painting Normalized model. |7.5|
| March 2nd 2023| Finished fixing EfficientNet, SimpleNN and 1DCNN so that they save to neptune. Also save functions like for visualization that I am using again and again into a single helper file so I don't have versioning errors. Also working on making DeepInsight work. Still a work in progress. Tomorrow need to finish up DeepInsight, and then start working on combining, assessing on all ten. |7.5|
| March 3rd 2023| Fixed so that chemical structure and pictures can take the stratified fold. Working on incorporating cell name, which will be one-hot encoded. Extraction works, implementation not yet. Need to add test and finish Deepinsight. No headway because I do a fit on the entire dataset because it is too big. |7.5|
| Mar 6th 2023| Adjusted the K-fold splitting so that we distinguish at the compound level, and that the Stratified K-fold actually works.  Got the SimpleNN to work with cell line as input to work, along with adding test set. Finished so that CP  and Chem Struct could take the stratified K-folds. |8.5|
| Mar 7th 2023| Working on getting answers to how well my individual models are doing, including with and without cell lines. Sent a whole bevy in to get tested, we will see if they work. Started working on DeepInsight, but getting strange values for the pre-processing steps. Many many nan values, need to investigate where these come from. |8.5|
| Mar 8th 2023| Working on a way to convert tabular data to image data. First tried with deepinsight, but didn't really work. Now trying IGTD, which is supposedly a better version, but having trouble with the actual creation of the pictures. Other than that, fixed Simple_NN and Simple_NN + Cell line. After I have my three models, going to start putting it together to see how the models work. |8.5|
| Mar 9th 2023| Tested various versions with different parameters of DeepInsight. Got some pretty decent results, can definently include in my analyses. Currently working on IGTD, because that would be a novel application that hasn't been used in this setting, specifically Kaggle Competition. Once that is finished, finished with the algorithms tested. |8.5|
| Mar 13th 2023| Got IGTD to work, but the results have not been the best. Have tried different hyperparameters (batch normalization etc), but not with a whole bunch of success. Should probably optuna it. But first, combine the various models and see if a synergistic effect is found tomorrow. Then fix optuna and run it overnight along with the image models. |8.5|
| Mar 14th 2023| Worked on combining chemical structure and deepinsight models into a joint model. Tested IGTD with pearson as well, and it didn't work well compared to DeepInsight. Taking much longer than I thought it would. |8.5|
| Mar 15th 2023| Meeting with Phil where we went through how we were going to pair CP and transcriptomic profiles. Also wants me to go through step by step what happens when we remove dosages outside of a specific range/non-similar cell lines. Discussed how to handle enantiomers, and the whether or not morgon fingerprints that take sterochemistry into consideration. Problems with running tian10 and the fact that I get faulty moas as well, which need to be fixed.  |9|
| Mar 16th 2023| Worked on creating diagrams in drawio so that I can have a good understanding about how the various files I used are related to each other if I need to fix batch id. Fixed Erik_efficient_net to take Tian10 and checking to see if it is working like it is supposed to. In the processing of fixing pre-processing from comments given by Phil. |9|
| Mar 17th 2023| Edited the helper functions to make them as general and flexible as possible, allowing for pre-processing and minimizing copy-pasting code as much as possible. Worked on trying to solidify into and then use os.path.  Running UMAP/PCA on non-processed data still not working yet, but Cell Line Analysis correlation is, however not the compound clustering within an MoA yet. |6|
| Mar 20th 2023| Figured out how to do PCA/UMAP to see if compounds cluster within a single MoA. Managed to get the labels on all of the graphs as well. In the process of creating functions which would allow me to test how normalization/restricting cell lines etc. would have for an impact on the ability to make differences. |8.5|
| Mar 21st 2023|Converted PCA/UMAP to a python script. Converted looking at compounds lost given dosage, high quality vs low quality splits and cell lines chosen to a python file. Then implemented removing splitting after having taken away low quality splits and ran through UMAP. Tomorrow (1. adjust prediction methods in order to ass if hq is better, 2. fix batch id 3. continue putting together models 4. check image normalization) |8.5|
| Mar 22st 2023| 1. adjusted prediction methods in order to run high quality and dosage restricted transcriptomic profiles. It didn't change anything significantly. 2. Fixed so that my classification breakdown and confusion matrix has labels that allow me to compare to the UMAP. 3. Implemented feature extraction followed by fine tuning for the compound model that works. Need to do for the other three models. 4. Ran all these models with hq, since that is the one that works currently.  |8.5|
| Mar 27thst 2023| Tyring to understand where the discrepancies between one function that finds the number of cmpds and profiles are different from another. I think it has something to do with the enantiomers (matches compounds), but when I try to fix it, it is still off.  |8.5|
| Mar 28th 2023| 1. Found the discrepancies between the two ways to look at the techniques, caused by adding interval [0, 100] in one and not the other (probably a number of blanks for dosage) 2. Looked at Ovidiu's presentation. 3.  Put together all of the models and also allowing for feature extraction followed by fintuning. Work on presentation tomorrow, including creating figures.march 2 |8.5|
| Mar 29th 2023| Worked on project presentation. For tomorrow, need to fix up powerpoint, including finishing up where clue data comes from as well finishing getting enough results, turning into a bargraph and go through it once.|5.5|
| Mar 30th 2023| Practiced powerpoint presentation several times for the halftime presentation. Saying goodbye to Ovidiu, looking and doing my half time presentation|6|
| April 3rd 2023| Working on the following: 1. label smoothing: testing making the model less confident by distributing hard label across a soft label. Used a next generation version and improved F1 score by 7% in the chemical compounds model. Need to test this in the cell painting, as well as check why normalization is so bad. 2. Testing different loss functions, it seems to make a difference.|8|
| April 4th 2023| Focused on cell painting. Tried incorporating soft labels for image normalization using technique from yesterday. Also switched around normalization so that it occurs before cutting into 256 by 256, which could improve the performance. If improved performance, will also make images larget, for example 512 by 512, and send it during the time I am traveling. Increased performance for SimpleNN, very difficult to distinguish one of the adrenergic MoAs.|8|
| April 5th 2023| Worked on streamlining code by creating a neptune.ai function. Also identified other places to focus on next week, including how to combine my models. Wrote on my project report.|7|
| April 6th 2023| Worked on making my popular science article as a good rough draft. Updated other parts of the report, including the abstract and limitations of the study. An improvement on my CP model, now trying 512 by 512 followed by lower ols to 0.01 and removing L2 regularization and adapting an adjustable learning rate. |5|




































