## Purpose of Github Actions Builds

### ⚠️ GitHub Actions builds are "FYI Builds" only at the moment. To deliver changes in a PR, you still need to do a `#build` RTC-based build like before. Ideally this will change in the future.

- Reduce feedback loop time for developer personal builds. Building and running all OpenLiberty FATs and unit tests with Github Actions takes less than 3 hours. With [category prioritization](#fat-category-prioritization) you can get FAT results for buckets you care about in as little as 30 minutes.
- Personal builds that are completely open. Non-members can create PRs where builds will run for their changes, and they can see logs/failures themselves -- even for FATs.
- Start getting off of legacy build systems (RTC)

## How to request a GH Actions builds

When you open a pull request, the build will start automatically. If you push changes to the PR branch (e.g. more commits) then a new build will start **and the previous build will be cancelled**.

If you want to create a PR, but are not ready to run a build for it yet, then open your PR [as a draft PR](https://github.blog/2019-02-14-introducing-draft-pull-requests/). Then, once you are ready for a build to be run you can convert it to a regular PR. Once you do this, a build will start.

## What runs in a GH Actions build

 - Validation
   - Check copyright headers
   - Check fats have been updated in categories
 - Basic build (i.e. `./gradlew assemble`)
 - Running unit tests (i.e. `./gradlew test`)
 - Running all OpenLiberty FATs effected by your PR (e.g. `./gradlew :com.ibm.ws.whatever_fat:buildandrun`)

## FAT categories

Individual FAT buckets are listed in a specific "category". Each category is a collection of 1 or more FAT buckets. As of writing this, there are over 50 FAT categories.

FAT categories are defined as basic text files under [`.github/test-categories/$CATEGORY`](https://github.com/OpenLiberty/open-liberty/tree/integration/.github/test-categories).

Each FAT category should take somewhere between 20-45 minutes. If a category regularly takes more than 1 hour to run, split it into two categories.

Within each FAT category, buckets run in the order in which they are defined in the category file.

For example, the contents of [`.github/test-categories/CDI_1`](https://github.com/OpenLiberty/open-liberty/blob/integration/.github/test-categories/CDI_1) are:

```
com.ibm.ws.cdi.2.0_fat
com.ibm.ws.cdi.annotations_fat
com.ibm.ws.cdi.api_fat
com.ibm.ws.cdi.beansxml.implicit_fat
com.ibm.ws.cdi.beansxml_fat
com.ibm.ws.cdi.ejb_fat
```

So when this category runs, first `com.ibm.ws.cdi.2.0_fat` runs, then `com.ibm.ws.cdi.annotations_fat`, and so on. 

❕ Use this characteristic to your advantage! Put newer buckets that your team cares about or are actively developing first in the category file. This will mean you get feedback on the bucket faster.

### FAT category prioritization

By default, FAT categories run in the following order:

1. Directly modified FATs in LITE mode (if any)
2. Directly modified FATs in FULL mode (if any)
3. FAT categories mentioned in the PR summary
4. All remaining FAT categories, in alphabetical order based on category name

To prioritize FATs related to your code changes, you can mention the category name in the PR text. 

For example, suppose I was making a PR that changed some stuff in the MP Metrics feature. The FATs I care about most are probably in the `MP_METRICS_1` and `MP_METRICS_2` category, so it would be nice if these categories ran first so I could detect any obvious issues with my changes early on in the build. To do this, I can just mention the category names in the PR summary. So my MP Metrics PR summary might look like this:

```
Adds feature XYZ to the mpMetrics-2.0 feature, which closes issue #1234.

Run these categories first:
MP_METRICS_1
MP_METRICS_2
```

### Editing FATs
When you add, remove, or rename a FAT the build will validate that the all the projects with "_fat" in their name 
exist in one of the text files under [`.github/test-categories/$CATEGORY`](https://github.com/OpenLiberty/open-liberty/tree/integration/.github/test-categories).

For example if you rename a FAT and forget to update it in test-categories you will get an error like:
```
Run .github/workflow-scripts/validate-tests.sh
Error: The following fat(s) need to be added to a category under .github/test-categories: > com.ibm.ws.sample_fat.1
Error: The following fat(s) need to be removed from a category under .github/test-categories: < com.ibm.ws.sample_fat.2
Error: Process completed with exit code 1.
```

This check runs before Open Liberty is built or any tests are run so it will fail quickly and let you know you need to add/remove
fat from categories.

To fix simply make the change locally and push a new or amended commit to github and a new build will start. 

## How do I view and interact with my build?

There are 3 ways you can get to the build for your PR:

1. The `Checks` section above the merge PR button:

![image](https://user-images.githubusercontent.com/5427967/97917479-25796500-1d1a-11eb-9061-1fcfb342af1d.png)

2. The `Checks` tab of a PR

![image](https://user-images.githubusercontent.com/5427967/97917389-0549a600-1d1a-11eb-94a4-150c5b20d421.png)

3. The `Actions` tab of the repo:

![image](https://user-images.githubusercontent.com/5427967/97917569-4346ca00-1d1a-11eb-9228-26c0f29aebc7.png)

To download content such as:
- The Liberty image built and used by the FAT tests
- Unit test results
- FAT output for failing FAT buckets

Select the top-level `OpenLiberty CI` section in the left-hand side of the build view:

![image](https://user-images.githubusercontent.com/5427967/97917776-9fa9e980-1d1a-11eb-94b4-9229cc43e683.png)

## run-libby-bot

You can cause some of these actions (e.g. I had a stuck copyright header check preventing merge) to (re)run by adding a 
```
#run-libby-bot
```
comment to your PR.


