Welcome to the MachineLearning wiki!

# Algorithm ID3
# High Level Design
The algorithm chosen was the ID3 algorithm[1] for building a decision tree. It works by iterating through the data over each attribute, splitting the data and determining the entropy of the newly created set. The split with the lowest entropy is then used as a rule to create a subset. This is performed recursively until 1. All objects are correctly classified 2. There is no split attribute within the subset or 3. There is no classes within the subset. In any of these cases the split set is turned into a leaf and a class is assigned to it. The attributes and thresholds for creating a node become rules and are used to classify future sets of data.

The machine learning algorithm was written in Java, due to its object orientated nature, which made it easier to create rule objects to store the various rules created. The student’s familiarity with the language was also a factor in the decision to use this programming language.

# Code Breakdown
The program was split into two classes, the main decision tree class which carried out the overall function of the algorithm and the Rules class, which created the rule object for storing the decision tree rules. Beginning with Decision tree class, Scanner was used to read in the CSV file into the program, where it was stored in an arraylist of arraylists of strings. The reasoning behind this design decision was arraylist flexibility when it came to size. By nesting the arraylist with arraylists we could now access the rows and each individual attribute within columns by using a nested for loop. This would be crucial further on in the program for recursively comparing data. The data was shuffled within the csvReader() class for later use.

Splitting of the data set into testing and training sets was carried out by two separate methods which took in the ArrayList<ArrayList<Strings>> as input. Here they were separated using a sublist() function , training being 2/3’s the overall set size and testing 1/3 the overall set size , meeting the requirements of the assignment. By keeping the split sets in the List<ArrayList> format they were more dynamic and easier to distribute to various methods within the program.

The Uniquecounts() method is important for calculating entropy and is used frequently throughout the program, its function of providing the count of various classes within the set also provided excellent de-bugging properties when it came to analyzing the output of each step within the program. Its use was well integrated throughout, being used by the counter classes, which in turn determined the best split on each on node. It achieved this by looping through the set, comparing the class with the preset classes determined in the counter() methods.

The various counter() methods determined what string would be searched for , they were also divided by their function , leading to 3 separate counter classes. This allowed for the storing of variables which where needed dynamically and couldn’t be overwritten. There make up consisted of passing in the desired type of owl string and the class column from the set, achieved through iteration of the rows within the set with a for loop. A counter was incremented each time the if loop was utilized and the end count was assigned to a variable for later use. The count methods consisted of trainer_counter (for calculating system entropy), counter(for calculating entropy of split sets) and print_counter (for printing the unique counts of the chosen split set.) The print statements within each for loop proved extremely useful when debugging, due to the prevalence of these methods throughout the program.

The output of the counter() methods was passed into entropy() where the entropy function was utilized for a triple classification. This had to be divided by the overall system entropy for normalization. To ensure the output value matched the type of the variable used (type double) the variables from the counter method where passed as doubles. The value for the entropy of the split was then returned from the method for use in the dividesets() method.

The dividesets() method is the core of the ID3 program. All the program functionality is utilized within this method. Its parameters are a list<ArrayList<Strings>>, which in this case is either the training or testing set. The use of nested loops allows us to iterate over each individual attribute and its value for each Classification thanks to the use of nested ArrayLists. Each threshold value is used to compare against the attribute value from the set used, if it is lower than the threshold it is put into split1 ArrayList , otherwise it is put into split2. The counter method is then invoked to provide the updated counts of the created splitset and the entropy is calculated. An if statement then compares the entropy of this split with the previously lowest entropy split, determining whether to overwrite the saved variables. This if statement will save the the best split of the input set, and the threshold and attribute which it split on. The split sets are then wiped to provide empty arraylists for the next iteration.

The second half of the dividesets() method is mostly concerned with printing the best split set after every attribute and threshold is checked. This proves useful for debugging, but also is necessary output at this stage of development, allowing the user to see what decisions the ID3 algorithm is making. 

Within the second half of the dividesets() method we utilize the rules object that has been created containing the parameters for threshold , attribute  and strings for left and right split. The variables best_split_attribute and best_split_thres are passed into the rule object as parameters. Determining the classification of the left and right nodes is achieved by passing the values from the print_counter into the left() and right() methods. Here the program compares the number of each type against a variable maxClass. If the variable is greater than maxClass , this becomes the classification of this leaf. The results from these methods are then passed in as strings to the Rules object. The generated rules are then added to the set_rules Arraylist for storing. Once This has completed the program has the rules for classification of the training set stored and ready for re-use.

The classification of the test set is done in the test() method , which takes in the test ArrayList which we create using the test_set method. A 2Xtest set size String matrix is initialized as a private variable outside the method to allow use within the performance method. Each row is iterated through and the actual classification type is retrieved. Using the rule object the rules attribute value is retrieved, using .get() function we access the value of that attribute from the class example and assign it to the variable compare value. Using a If statement we then compare this value with our rule value. If the value is lower than Rule value It is assigned the getLeft() class , else if is assigned the getRight() class. The actual and predicted values are then added to the Classification String Matrix.

The performance() method then loops through the string matrix , using .contains function to determine whether our predicted value equals our actual value , if it does , a counter is incremented. This is then divided by overall class size to determine our classification accuracy.

# Test & Results
Testing was carried out to determine the ability of the program to correctly classify owls from the provide data set owls.csv. The data included 4 attributes, body length, wing length, body width and wing width. Using these attributes, the classification algorithm had to determine a suitable set of rules to correctly classify each owl.

The program was run 10 times, collections.shuffle function ensuring each testing and training data set was different. A breakdown of the individual results and data is shown below. (For space reasons I’ve chosen to omit the data sets that are usually printed to console)

**1.** The set count of the training set(right) shows the breakdown of owls. Using two thirds of the overall set gives us the subset of 89 in total.

**2.** After the first split created from dividesets() the program has determined splitting attribute column 1(wing length) to provide the best split entropy. The chosen threshold of 5.1 mostly separates the Long Eared owls from the barn owls and snowy owls. This is then made the first rule.

**3.** The Split set ArrayList<ArrayList<String>> that is above threshold is then returned, and run back through the divideset() method again. This iteration is repeated until the set cannot be split any further.

**4.** The right node is then split; this determines that attribute 2 (body width) at threshold of 4.8 will split the node with best entropy. If the body width is less than this threshold the algorithm classifies it as a BarnOwl. As we can see by the count of each set, the data sets are reduced as far as possible so we don’t run the divideset() method again.

**5.** We next run the test set into our test method, which is utilizing the rules created above. 

**6.** The performance of the algorithm on the test set was 52%.

The program was run 10 times, and the classification accuracy of the test set was output of each run:
The average classification accuracy of the algorithm is 50%.

# Conclusions
In conclusion, the ID3 algorithm was implemented correctly, certain points could be improved upon to increase CA. These would include the addition of Information Gain and improvement of the overall ability of the program to be more dynamic across the range of attributes.
By implementing information gain as well as entropy, the program would be able to implement the C4.5 algorithm which would have a greater ability to classify best splits and therefore improve the overall accuracy of the classification.

# Observations
The ID3 algorithm implemented had an average classification accuracy of 50%. With a max CA of 63% and a minimum CA of 15.21%. Upon analysis the minimum CA came about from the program selecting the same threshold and attribute for both rules, giving a poor split entropy.

References
[1]	Quinlan, J.R. (1986) Machine Learning, 1(1), pp. 81–106. doi: 10.1023/a:1022643204877.
