Apperently each equation will need to be converted through http://chart.apis.google.com/chart?cht=tx&chl.
Using such API it is possible to have math equations in GitHub wikis.

The structure could be:
````
![f1]
[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}}
````

Which yields:

![f1]

[f1]: http://chart.apis.google.com/chart?cht=tx&chl=m=\frac{m_0}{\sqrt{1-{\frac{v^2}{c^2}}}}

[Reference](https://stackoverflow.com/questions/22236977/latex-math-in-github-wikis).