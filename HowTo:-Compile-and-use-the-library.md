The purpose of this wiki page is to briefly outline how to use the compile and use the Flinders.Foundation library. 

## Assumptions ##

It is assumed that:

- You have a working knowledge of [UiPath Studio](https://www.uipath.com/product/studio).
- Your copy of UiPath Studio is correctly installed.
- You have a working knowledge of [using Git with UiPath studio](https://docs.uipath.com/studio/docs/git-version-control).

## Prerequisites ##

The following points are required to use and compile the library.

- A copy of the [Flinders.Foundation.Testing](https://github.com/flindersuni/rpa-Flinders.Foundation.Testing) library package is in a folder used as a [user defined package source](https://docs.uipath.com/studio/docs/managing-activities-packages).

## Setup the Flinders.Foundation project ##

To setup the project:

1. Clone the Flinders.Foundation repository in UiPath.
2. Open the project in UiPath studio.
3. Copy the `ConstantValuesDist.xaml` file as `ConstantValues.xaml`.
4. Update the values in the `ConstantValues.xaml` file to your organisation specific values. 

## Test the Flinders.Foundation library ##

To test the library:

1. Ensure the Flinders.Foundation.Testing package is available in a user defined package source.
2. Create a configuration file with the appropriate values in the `..\Configuration\Flinders.Foundation` directory.
3. Open the `InvokeTestSuite.xaml` workflow.
4. Run the workflow.
5. The results of the tests are stored in the `..\TestResults\Flinders.Foundation` directory.

## Use the Flinders.Foundation library ##

To use the library:

1. Ensure the Flinders.Foundation package is available in a user defined package source
2. Add the Flinders.Foundation library as a dependency to your project
3. Drag the activities onto the workspace as you would any other activity.
4. Brief documentation on each activity is available in this wiki. 