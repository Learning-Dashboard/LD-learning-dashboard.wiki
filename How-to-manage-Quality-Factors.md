:rewind: [[User Guide]] >> 7. Configuration >> 7.2 How to manage Strategic Indicators <br>
:arrow_backward: 7.1. [[How to manage Strategic Indicators]] | 7.3 [[How to manage Products portfolio]] :arrow_forward:

***

In order to configure the Quality Factors, the user must go first to the Configuration area by clicking on the last option of the menu. 

The contextual menu shows the **Quality Factors** option, which shows the view that enables the quality factors configuration. 

# New Quality Factor
First, the user needs to select the project on the left side of the view, the quality factors already created for that project will be listed below. 

Then, the user must click on the **New Quality Factor** button, and the system will guide the user through the necessary steps in order to create a new quality factor. 

The user must write the name of the quality factor (mandatory), and he/she can write a description or specify minimum acceptable value for the quality factor (threshold related with _Quality Alerts_ functionality). Then, it is necessary to choose the metrics to compute the factor by selecting them from the **Available Metrics** column and placing them in the **Selected Metrics** column.  

![Quality Factors creation](https://user-images.githubusercontent.com/48628943/108365841-f66afe80-71f7-11eb-89bf-5ac4a9bd46c3.png)
If the user wants to define this factor with weighted average, he/she have to select de corresponding option under **Selected Metrics** column. It will be shown the corresponding form, where the user can especify the weights for metrics which compose this quality factor. Otherwise dashboard will calculate this quality factor with a normal average as default option.

<p align="center">
<img src="https://user-images.githubusercontent.com/48628943/96372203-229d4280-1166-11eb-85e2-e6a61fb538e8.png" width="40%" height="40%">
</p>

If the form is not completed correctly, dashboard will show the next error message. Also it won't be possible continue if the total sum of weight for metrics is not equals to 100 percent.

<p align="center">
<img src="https://user-images.githubusercontent.com/48628943/80367285-1c02d200-888b-11ea-8b47-52e72558f3bf.png" width="40%" height="40%">
</p>

Finally the user must click on the **Save Quality Factor** button in order to save the new factor in the system.

# Edit Quality Factor

In order to modify a factor from a concrete project, the user should select the project and then the factor from the list (on the left), and use the **Save Quality Factor** button (at the bottom). 
In order to modify if this factor use weighted average of its metrics to calculate it or not, it's possible to use the same form as explained previously in quality factors creation section.

![Quality Factor edition](https://user-images.githubusercontent.com/48628943/108366320-8446e980-71f8-11eb-8732-680d1cea756f.png)

# Delete Quality Factor

In order to delete a quality factor from a concrete project, the user should select the project and then the factor from the list (on the left), and use the **Delete Quality Factor** button (at the bottom). 

After that you have to confirm your action, if you accept so the sistem will proceed to delete this quality factor, in case it is not involved in any strategic indicator computation, it will be deleted from data base and you won't be able to see it on dashboard. 

In oposite case the user will see the following error message:
<p align="left">
<img src="https://user-images.githubusercontent.com/48628943/96372451-1a91d280-1167-11eb-8e17-0615d3e587cb.png" width="40%" height="40%">
</p>

