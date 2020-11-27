The following describes the a [robot](https://robot.obolibrary.org/) template and merge workflow within ENVO. 


## Step 0) 

Install [robot](https://robot.obolibrary.org/) following the `Getting Started` instructions. 

## Step 1) 

Using a google doc as the input for a Robot template, collaboratively edit and revise the new term requests. Here we used [this template](https://docs.google.com/spreadsheets/d/1Xt3BHNz-pP2ggJq_asPPcuKuGEAKtbT3MU2wFLTnCmQ/edit#gid=0), but for the doc page we'll have a template version which people can copy for a new project. Create a new [ENVO github issue](github.com/environmentontology/envo/issues) for this, and link the new template there, making sure to give permission to all necessary parties. 

Not that subclass and equivalence axiom class expressions can be added using robot templates but if there more than a single term (e.g. `fog` or `ice fog`) they will need to be wrapped in parenthesis. For example, in the `subclass axiom` column we can add: `('composed primarily of' some 'water ice')`. 

## Step 2) 

Once the domain experts and ontologists are satisfied with the new additions, download the google spreadsheet as a csv file:

<img width="679" alt="image" src="https://user-images.githubusercontent.com/12255688/100475205-86455480-30b0-11eb-9eb4-58ca42a5a04f.png">


## Step 3) 

On the command line: 

1) Make sure you're up to date by running `git pull`

2) Checkout a branch corresponding to the new github issue, e.g., `git checkout -b issue-xyz`. Proceed with the remaining steps while on that branch. 

## Step 4) 

Move or save the downloaded csv file to the `envo/src/envo/modules` directory saving the file as `temporary_robot_template.csv`. Make sure to save the file using `UTF-8` formatting. Using excel on a mac select it here:

<img width="269" alt="image" src="https://user-images.githubusercontent.com/12255688/100475958-63b43b00-30b2-11eb-8dd1-40bbd3b8bfe9.png">

Note that some special characters, e.g., `°` or `ö` will not be saved properly during the google download process. If the template contains such characters, copy and paste the entire google template sheet into the local csv file (making sure to delete the contents of the latter prior to pasting in case the number of columns has changed). 

## Step 5) 

Now that the temporary robot template `csv` file is in place, you'll need to compile it into `owl` format using the following [robot](https://robot.obolibrary.org/) command. Note that the newly created file will be in [OWL Functional](http://www.w3.org/TR/owl2-syntax/) but will have a `.owl` extension. Run the command from `envo/src/envo`.

```
robot template --template modules/temporary_robot_template.csv -i envo-edit.owl --prefix "RO:http://purl.obolibrary.org/obo/RO_" --prefix "ENVO:http://purl.obolibrary.org/obo/ENVO_"  --ontology-iri "http://purl.obolibrary.org/envo/modules/temporary_robot_template.owl" convert --format ofn -o modules/temporary_robot_template.owl
```

This will create a new file `modules/temporary_robot_template.owl` you can examine it with protege to make sure it is as expected. Note that although this module imports terms used in axioms (such as superclasses), it only "knows" about labels of terms which have been defined in the template. For example here the template will only display `ENVO_01000903` not `blizzard`. Once merged this will no longer be an issue. 
<img width="159" alt="image" src="https://user-images.githubusercontent.com/12255688/100476863-b262d480-30b4-11eb-8f9e-2bccd2b0370a.png">


## Step 6) 

Next, [merge](https://robot.obolibrary.org/merge) the newly generated owl file into the editors file: `envo-edit.owl`. Note that 1) the `--collapse-import-closure false` flag will prevent direct imports from being merged in; 2) By default [robot merge](https://robot.obolibrary.org/merge) will only include the ontology annotations from the first input, `envo-edit.owl` thus preserving its annotations; 3) Like in the template command above, [robot convert](https://robot.obolibrary.org/convert) is chained after the first command, allowing owl functional syntax to be used while maintaining a `.owl` file extension.


```
robot merge --input envo-edit.owl --input modules/temporary_robot_template.owl --collapse-import-closure false convert --format ofn --output envo-edit.owl
```

Examine the changes made to `envo-edit.owl` by running a diff checker such as `git diff` or `git difftool` to make sure the only additions are those expected from the contents of the robot template. Once satisfied, commit the new changes by running a command such as the following. To that commit message you can optionally add a reference to the github issue e.g., `#xyz`.

```
git commit envo-edit.owl -m 'Run robot merge to add template terms to edit file'
```


## Step 7) 

Finally, in a series of subsequent manual commits in protege, make sure to move all the `database_cross_reference` annotations for definitions and comments as annotation properties to the appropriate annotation properties, and remove the temporary references. 

For example change:

<img width="371" alt="image" src="https://user-images.githubusercontent.com/12255688/100480267-cc091980-30be-11eb-94ab-f0441bd75e8c.png">


To the following manually in protege. 

<img width="373" alt="image" src="https://user-images.githubusercontent.com/12255688/100484772-b2220380-30cb-11eb-99d6-63ac4935934c.png">

A Reasonable practice would be to make one commit message per term changed e.g., `git commit envo-edit.owl -m 'Fix dbxref for blizzard'`. Make sure to save the database_cross_references as IRIs:

<img width="512" alt="image" src="https://user-images.githubusercontent.com/12255688/100481767-2ad09200-30c3-11eb-91c6-53e1cd2e0cb6.png">


## Step 8) 

Once completed you can run `git push`. Note that github on the command line will ask you to set origin master the first time to configure how to push correctly.


# Note:

If at any time you make a mistake after having committed you can always revert the branch back to a previous correct commit with a command like: `git revert --no-commit a206a333d507a6071bb93622163353fe4a46097c..HEAD`

