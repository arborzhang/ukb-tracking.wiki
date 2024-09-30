These are the steps to setup the project after it gets approved
(adjusted from the website: https://steno-aarhus.github.io/ukbAid/initial-setup.html)

The following steps are performed at your own local computer. 
# Step 1: Install the pak and ukbAid package 


install.packages("pak")
pak::pak("steno-aarhus/ukbAid")


#computer has Git configured properrly 
ukbAid::setup_git_config("Jie_evezhang", "arbor.jiezhang@gmail.com")
#should get an output showing your user.email and user.name.

##get personal access token (PAT)
usethis::create_github_token()
##REMEMBER TO SAVE THE TOKEN 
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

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

##for dmm(12.19) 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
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

##new code: 2024-2 to 2024-8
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

#run this function in the console
gitcreds::gitcreds_set()

##########################################################################
#####colone the project repository##################################################
##########################################################################
#download (“clone” in Git language) the project repository 
usethis::create_from_github("steno-aarhus/kimo")
#project will be created
#.Rproj file, data, data-raw, and doc so that the project starts up in RStudio.

##########################################################################
#####selected variables ##################################################
##########################################################################
#go to the project folder, and open data-raw, chose variables at project-variables
#after selecting variables, go to commit and make commit message, commit and push
#check github account whether the variable list has been updated
#https://github.com/steno-aarhus/kimo

