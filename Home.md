# Global Params Documentation
To use this [IWizard](http://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard(v=vs.100).aspx) implementation follow these steps:
1. Ensure that this assembly is deployed to the GAC on any system that will use the template
1. Modify all of the .vstemplate files in the template to include the WizardExtension element below

**Example Usage of GlobalParams v1.0**
```xml
<WizardExtension>
  <Assembly>GlobalParams, Version=1.0.0.0, Culture=neutral, PublicKeyToken=ea5a5299819fb7c0</Assembly>
  <FullClassName>GlobalParams.WizardMPT</FullClassName>
</WizardExtension>
```

**Example Usage of GlobalParams v1.1**
```xml
<TemplateContent>
<!-- When using the MappedProjectTemplate configuration with GlobalParams do not include templates here -->
</TemplateContent>
<WizardExtension>
  <Assembly>GlobalParams, Version=1.1.0.0, Culture=neutral, PublicKeyToken=ea5a5299819fb7c0</Assembly>
  <FullClassName>GlobalParams.WizardMPT</FullClassName>
</WizardExtension>
<WizardData>
  <Settings>
    <MappedProjectTemplate name="$projectname$.Web" path="Web\$projectname$.Web" template="Web\$projectname$.Web.vstemplate" />
    <MappedProjectTemplate name="$projectname$.Shared" path="Shared\$projectname$.Shared" template="Shared\$projectname$.Shared.vstemplate" />
    <MappedProjectTemplate name="$projectname$.App" path="App\$projectname$.App" template="App\$projectname$.App.vstemplate" />
  </Settings>
</WizardData>
```

To define a user interface and leverage the global parameters follow these steps:
1. Create a project that references this assembly
1. Create an object that derives from GlobalParams.WizardMPT
1. Override the methods required for your functionality

   * The "OnBeforeOpeningFile" method is invoked when the method [BeforeOpeningFile](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.beforeopeningfile(v=vs.100).aspx) is called by from Visual Studio
   * The "OnProjectFinishedGenerating" method is invoked when the method [ProjectFinishedGenerating](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.projectfinishedgenerating(v=vs.100).aspx) is called by from Visual Studio
   * The "OnProjectItemFinishedGenerating" method is invoked when the method [ProjectItemFinishedGenerating](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.projectitemfinishedgenerating(v=vs.100).aspx) is called by from Visual Studio
   * The "OnRunFinished" method is invoked when the method [RunFinished](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.runfinished(v=vs.100).aspx) is called by from Visual Studio
   * The "OnShouldAddProjectItem" method is invoked when the method [ShouldAddProjectItem](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.shouldaddprojectitem(v=vs.100).aspx) is called by from Visual Studio
   * The "OnBeforeRunStarted" method is invoked when the method [RunStarted](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.runstarted(v=vs.100).aspx) is called by from Visual Studio and before any modifications are made. If the returned Boolean value is false modifications will NOT be made.
   * The "OnAfterRunStarted" method is invoked immediately prior to exiting the [RunStarted](https://msdn.microsoft.com/en-us/library/microsoft.visualstudio.templatewizard.iwizard.runstarted(v=vs.100).aspx) method.

**More Info:**  
[How to: Use Wizards with Project Templates](http://msdn.microsoft.com/en-us/library/ms185301(v=vs.100).aspx)  
[How to: Create Multi-Project Templates](http://msdn.microsoft.com/en-us/library/ms185308(v=vs.100).aspx)  
[Template Parameters](http://msdn.microsoft.com/en-us/library/eehb4faa(v=vs.100).aspx)  
[Global Parameters - Complete List](https://github.com/tpalacino/GlobalParams/wiki/Global-Parameters---Complete-List)