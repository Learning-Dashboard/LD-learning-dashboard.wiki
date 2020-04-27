:rewind: [[User Guide]] >> 6. Configuration >> 6.1 How to manage Strategic Indicators <br>
:arrow_backward: 5. [[Product Portfolio Quality Assessment Visualization]] | 6.2 [[How to manage Products Portfolio]] :arrow_forward:

***

In order to configure the Strategic Indicators, the user must go first to the Configuration area by clicking on the last option of the menu. 

The contextual menu shows the **Strategic Indicators** option, which shows the view that enables the strategic indicators  configuration. 

# New Strategic Indicator
First, the user needs to select the project on the left side of the view, the strategic indicators already created for that project will be listed below. 

Then, the user must click on the **New Strategic Indicator** button, and the system will guide the user through the necessary steps in order to create a new strategic indicator. 

The user must write the name of the strategic indicator (mandatory), and he/she can write a description. Then, it is necessary to choose the factors to compute the strategic indicator by selecting them from the **Available Factors** column and placing them in the **Selected Factors** column. In the case that the strategic indicator assessment is computed using a Bayesian network, the assessment model file (Bayesian network) must be uploaded. 

![Strategic Indicator creation](https://user-images.githubusercontent.com/48628943/80364415-2cfd1480-8886-11ea-93a4-5b2aa66a5569.png)
If the user wants to define this strategic indicator with weighted average, he/she have to select de corresponding option under **Selected Factors** column. It will be shown the corresponding form, where the user can especify the weights for factors which compose this strategic indicator. Otherwise dashboard will calculate this strategic indicator with a normal average as default option.

![Weighted Strategic Indicator creation](https://user-images.githubusercontent.com/48628943/80366864-4d2ed280-888a-11ea-91c4-70444ddf62f1.png)

If the form is not completed correctly, dashboard will show the next error message. Also it won't be possible continue if the total sum of weight for factors is not equals to 100 percent.

![Weighted Strategic Indicator creation error](https://user-images.githubusercontent.com/48628943/80367285-1c02d200-888b-11ea-8b47-52e72558f3bf.png)

Finally the user must click on the **Save Strategic Indicator** button in order to save the new strategic indicator in the system.

# Edit Strategic Indicator

In order to modify a strategic indicator from a concrete project, the user should select the project and then the strategic indicator from the list (on the left), and use the **Save** button (at the bottom). 
In order to modify if this strategic indicator use weighted average of its factors to calculate it or not, it's possible to use the same form as explained previously in strategic indicator creation section.

![Strategic Indicator edition](https://user-images.githubusercontent.com/48628943/80364734-b14f9780-8886-11ea-90ed-09595b6a23f0.png)

# Delete Strategic Indicator

In order to delete a strategic indicator from a concrete project, the user should select the project and then the strategic indicator from the list (on the left), and use the **Delete** button (at the bottom). After that you have to confirm your action, if you accept so this strategic indicator will be deleted from data base and you won't be able to see it on dashboard.

![Strategic Indicator delete](https://user-images.githubusercontent.com/48628943/80365176-7732c580-8887-11ea-859a-74b25889797c.png)

