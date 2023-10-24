Implementing feature flags is a way to deploy a piece of code in production while restricting access to only a subset of users. <sup>(1)</sup>

Next few points are a discussion on how this was implemented in our project to selectively remove the "Search this area" button:

- To implement feature flags, we created a custom react hook [useFeatureFlag](https://github.com/hackforla/food-oasis/blob/develop/client/src/hooks/useFeatureFlag.js) which returns a boolean, based on if the environment variable ```REACT_APP_FEATURE_FLAGS``` is present in the ```.env.local``` file (the .env.local file was added to the local environment with the aforementioned environment variable). 
- The ```/client/.env.local``` path was also added to the [.gitignore](https://github.com/hackforla/food-oasis/blob/develop/.gitignore) file so that the file is not part of the repo, however, .env.local file can be added in another environment, to use the environment variables as required. (A copy of .env.local file, named ```dotenvdotlocal```, used for PR 1827, can be found in the development folder of our google drive [here](https://drive.google.com/drive/folders/1YikFRuwLIu2vOl5L_MyeE_C8SFtr4l1r)).
- Finally, we passed the ```advancedFilter``` parameter in the custom hook function within the [resultmap.js](https://github.com/hackforla/food-oasis/blob/develop/client/src/components/FoodSeeker/SearchResults/ResultsMap/ResultsMap.js) file as follows: ```const hasAdvancedFilterFeatureFlag = useFeatureFlag("advancedFilter");``` [permalink](https://github.com/hackforla/food-oasis/blob/779c5e5d3221faf207258a6d079c557ef461f8bd/client/src/components/FoodSeeker/SearchResults/ResultsMap/ResultsMap.js#L78). The boolean value thus returned (depending on if the env variable is present in .env.local file) was then used with the "search this area" button (in [this](https://github.com/hackforla/food-oasis/blob/779c5e5d3221faf207258a6d079c557ef461f8bd/client/src/components/FoodSeeker/SearchResults/ResultsMap/ResultsMap.js#L205) line) to turn on or off its visibility.

Similarly, this custom hook can be used while developing other features.

**References/Resources**

1. https://www.oreilly.com/library/view/managing-feature-flags/9781492028598/ch01.html
2. [PR where this was implemented](https://github.com/hackforla/food-oasis/pull/1827).
3. Link to [development folder](https://drive.google.com/drive/folders/1YikFRuwLIu2vOl5L_MyeE_C8SFtr4l1r) in Google drive.