Sedela is a research project aiming at developping learner autonomy

sedela is also the *current* name of our application supporting this process. Another shorter name could be ALE for Autonomous Learner Environment.

# Folder Structure

This application is developed under Angular Framework, following [its style guide](https://angular.io/guide/styleguide)

Our application is designed with some *basic components*, and provide *user functionalities* supporting self reflection et al.

Hence folder structure is the following:
* Sedela 
    * src
        * app
            * basic
                * editor -- the editor for reflexive writing
                * evidenceMgt -- this is a folder view of all collected data
                * forum -- a basic forum to discuss between peers 
                * model -- access to data 
                * skillForm -- a form to assess its skills
                * sharing -- show which evidence is shared with who 
            * functionalities
                * reflectiveWriting -- provide different views to support a social reflective writing process
                * skillsMonitoring  -- provide different views to support a social skills monitoring process
        * assets  
            * environment -- dedicated to editor
            * fonts -- dedicated to editor 
            * format -- dedicated to editor

#Doctypes 

Sedela manages evidences, forums, skills, skills framework 

* evidence 
    * content are simply files, hence based on io.cozy.files doctype
    * an evidence is also a becoming an evidence, because of (self-)reflection on it, hence it includes 
         * evidence file
         * self comment 
         * forums for discussion


* forum
