# Test Cases

| TestID |                    Name                     | Description                                                                                                          | Passed? |
| :----: | :-----------------------------------------: | :------------------------------------------------------------------------------------------------------------------- | :-----: |
|  TC1   |         testAddRecipeMoreThanthree          | The Recipe Book cannot add more than three Recipe if add more it should fail                                         |   No    |
|  TC2   |              testAddSameRecipe              | The Recipe Book cannot add the same recipe into the list.                                                            |   Yes   |
|  TC3   |           testAddBlankNameRecipe            | The Blank name in recipe canont be add into Recipe Book                                                              |   No    |
|  TC4   |              testDeleteRecipe               | Test delete recipe function that work correctly                                                                      |   Yes   |
|  TC5   |            testDeleteNullRecipe             | The delete function cannot be delete the null recipe                                                                 |   Yes   |
|  TC6   |        testDeleteNegativeArrayRecipe        | The delete function should throw the exception to catch the ArrayIndexOutOfRange When input the negative number.     |   No    |
|  TC7   |          testDeleteRecipeNotInList          | The delete function should throw the exception to catch the ArrayIndexOutOfRange When input the out of range number. |   No    |
|  TC8   |               testEditRecipe                | Test the edit recipe function that work correctly                                                                    |   Yes   |
|  TC9   |         testEditNegativeArrayRecipe         | The edit function should throw the exception to catch the ArrayIndexOutOfRange When input the negative number.       |   No    |
|  TC10  |           testEditRecipeNotInList           | The edit function should throw the exception to catch the ArrayIndexOutOfRange When input the out of range number.   |   No    |
|  TC11  |    testAddPositiveIngredientToInventory     | Test the Add Inventory Function with positive integer                                                                |   No    |
|  TC12  |    testAddNegativeIngredientToInventory     | Test the negative to the ingredient value in the add inventory function                                              |   No    |
|  TC13  |          testAddInventoryException          | Use the string as a ingredient value in the add inventory function                                                   |   Yes   |
|  TC14  |             testCheckInventory              | Test the check inventory function in the normal way to use it                                                        |   Yes   |
|  TC15  |            testPurchaseBeverage             | Test the make coffee function in the normal way                                                                      |   Yes   |
|  TC16  |      testPurchaseBeverageWithInventory      | Test the make coffee function and check the inventory that ingredient is reduce after making coffee                  |   No    |
|  TC17  |     testPurchaseBeverageWithNullRecipe      | Test the make coffee function with the null recipe in recipeToPurchase                                               |   No    |
|  TC18  | testPurchaseBeverageWithNotEnoughIngredient | Test the make coffee fucnction that recipe is consumed more ingredient than the inventory                              |   Yes   |
|  TC19  |   testPurchaseBeverageWithNotEnoughMoney    | Test the make coffee function that customer not have enough money to buy the coffee                                  |   Yes   |
