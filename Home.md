Welcome to the Bayesian_Network wiki!

 This is a python implementation of the algorithm explained in the paper *"A Bayesian Method for the Induction of Probabilistic Networks from Data"* from Gregory F. Cooper and Edward Herskovits (1992).

 The algorithm generates a probabilistic network, knowing a dataset. Such a network permits to define the dependence probabilities between the existing variables. The algorithm will search the network structure which has the highest probability of existing. The network can be visualized as a graph. 

## Principle of the code

 The file _**Bayes_Proba_Bs.py**_ calculates the probability of a network Bs on the dataset D. We note that probability P(Bs,D). The algorithm compares the probabilities of different Bs knowing the same dataset, but we know from the Bayes' theorem that :

 ![Bayes theorem](http://mathurl.com/jx33fbo.png)

Hence, we are interested in looking for the Bs that maximizes P(Bs,D). The details of the formula of that probability are explained on [Cooper's paper](http://link.springer.com/article/10.1007/BF00994110).    
  

The file _**Bayes_Find_Bs.py**_ generates networks according to the method chosen. The different methods possible are presented below. 

### Random
 Generates an adjacency matrix where the parents and children are chosen randomly. A variable cannot be its own parent.
### Best_Random
 Keeps the best network out of 1000 generated with the Random method.
### K2
 Heuristic greedy algorithm presented in Cooper's paper. The principle is to suppose at first that each variable has no parent and to add a parent if it increases a certain score.  
### K2_emptymatrix
 Improvement of the above algorithm. Keeps the same principle, but adds a parent if it increases the total probability of the adjacency matrix. Results more precise but longer. Default mode.
### K2_add_to_matrix
 Same principle as the above one but build the adjacency matrix step by step and adds each parents instead of testing an (almost) empty matrix.  


The file _**sampling.py**_ samples the data into a certain number of classes. There are two ways to sample the data : the one by default is to sample according to the rank of the data, and the second one is to sample it according the value of the data. 

For example, let us take a variable with the value of its 9 cases [2,3,4,5,6,7,8,17,6]. We decide to sample it into 3 classes. The 'Value' way of sampling will cut the sample every 1/3 and assign each value to its right class. Here, 1/3 is (17-2)/3=5, hence the second cut will be for the value 10. Let us call the classes a, b and c. The result will be [a,a,a,a,b,b,b,c,b].
Now, with the 'Rank' sampling, we consider only the rank of each value and keep 1/3 of the values in each class. The result will be [a,a,a,b,b,c,c,c,b].

There are also two principles to sample the data. The first one that as it is presented right above, and the second one which works with weights. One value will not belong anymore to the first or the second class for example, but it will maybe belong at 20% to the first class and at 80% to the second one. The distribution of the weight accords to the figure below.

![distribution](https://s10.postimg.org/r02fuzn6h/pds.png)

The file _**Bayesian_method.py**_ contains the main function that executes the whole code. But in order to simplify the user's run, a _**main.py**_ file has been written. 

## Main 

The file _**main.py**_ gives a menu to the user. Three different tests are available in this menu in order to verify the algorithm. The option 0 gives the user the possibility to try the algorithm on its own dataset.

The dataset has to be in a **.csv** file containing a table where the **columns are the variables** and the **rows represent the different cases**. The table can only contain **float or integer** values, and labels ain't supposed to figure in this file. 

**Two possibilities** are offered to the user who wants to run the algorithm on his dataset. 
The first one, which will allow him to repeat easily and quickly the process is to enter the parameters he wants in the _configuration.txt_ file. An explanation of how to write this file correctly is available a bit further. 
The second option is to enter the parameters directly in the line command interpreter when the instructions ask it for. The user has the possibility to change the parameters he wants or keep the default ones. 

### Parameters
* Infile : .csv file containing the dataset. Columns contain the variables and the rows the cases. 
    
    **Optional**
    * data_labels :  list of the variables in the right order. Only used if Draw_graph=True
    * Nbr_max_parents : int, set the maximum number of parents for each variable. Default = 3
    * Nbr_sampling : int, number of classes to sample the data. Default = 3
    * SamplingType : {'Rank','Value'} 
        Method to sample the data
         - Rank : Default, sorts the data for each variable and samples it in Nbr_Sampling classes of same size.
         - Value : samples the data of each variable regarding the values of the data. The sample section will be (max-min)/Nbr_Sampling
    * Weight_Sampling : bool, to sample with weight. Default = False
    * method : {'Random', 'Best_Random', 'K2', 'K2_emptymatrix','Test'} 
        Method used to generate the network
         - Random : generates a random network.
         - Best_Random : keeps the best network out of NbrTests random networks.
         - K2 : greedy algorithm which keeps the network with the best score jk(). 
         - K2_emptymatrix : greedy algorithm which constructs the network with the 
           most probable parents, considering the other variables without parents. Default method.
         - K2_add_to_matrix : greedy algorithm which constructs the network by adding the 
           most probable parents to the parents already set up. 
         - Test : Mode to test a network Bs_test given as argument.
    * Bs_file : **.csv** file containing the adjacency matrix representing a network to test. Used only if the method='Test'.
    * NbrTests : int, number of networks tested with the Best_Random method. default = 1000
    * NbrLinks_default : True or int. Number max of variables that will have parents with the Random and the Best_Random method.
                         If True, the number is equal to the number of variables. Default = True.
    * Draw_graph : bool, to visualize the results as a directed graph with a Spring layout. Default = False. 
    * Nbr_iter : int, number of iterations for the Spring layout. Default = 30.

### configuration.txt
In order to make a new configuration in that file, the user should follow this example. 
Default parameters are settled and only the parameters that need to be changed should be added. 
Example : 

[Name_of_the_configuration]  
infile = myfile_containing_5_variables.csv  
data_labels: var1,var2,var3,var4,var5  
method : Test  
Bs_file: myAdjacencyMatrix.csv  
NbrLinks_default: 3  
Draw_graph: True  