The webpage to launch a compliance pipeline can be found here: https://libh-proxy1.fyre.ibm.com/cognitive/pipelineRequest.html?pipelineId=295618e8-32e9-4b6a-af37-e296be17f45e

# Gotchas to be aware of
Parts of the FAT come from `product_image_artifact_execution_id` (see below) and parts come from `bucket_image_artifact_execution_id`. If these are too different you will get exceptions. 

The other thing to note is we only store product images urls for 10 days after we are first told about it. So if you request mpcompliance more than 10 days after the GM release build is run the pipeline will hang waiting until it timesout waittng for a product image to appear that never will

# Configure Your Pipeline
You will have to set the following properties. 
- `product_image_artifact_execution_id` this is the build that produced the image of liberty you are verifying for compliance. It must be the exact image, not any image with the right liberty version. Confirm with the release team which image they wish to verify, they should be able to provide you with a link to a zip file containing that image.
You may need to then speak to the cognitive team to identify which pipeline produced the image.
- `bucket_image_artifact_execution_id` this is the build that compiled the fat_tck you wish to use to verify liberty. This can be any build where the fat_tck downloads the correct tck form maven. See the section Creating A Personal Build to Get The Right Tck if OpenLiberty’s integration branch does not have what you need.
- `changes_summary_artifact_execution_id`: Give this the same value as  product_image_artifact_execution_id
- `outputPath`: Unless you need to download and debug test failures (which you can do from the cognative UI anyway) you can ignore this.
- `extraFatOutputPath`: Set this to a location on LibertyFS where you will be able to download the results. I recommend `/liberty/dev/Xo/platforms/ciorchestrator/<yourname>_mpcompliance`
Retreve Your Results
Assuming you set `extraFatOutputPath` to  `/liberty/dev/Xo/platforms/ciorchestrator/<yourname>_mpcompliance` you can navigate to `https://libertyfs.hursley.ibm.com/liberty/dev/Xo/platforms/ciorchestrator/<yourname>_mpcompliance/`

Inside you will find the following directory structure 
```
extras
    └ <pipeline-uid>
        ├ <a file ending adoc> this file is here because of a bug. Pet the bug. Then ignore it
        └ extras/
               └ <more files ending adoc> these are the ones you need.
```

# Process Your Results
Once you have downloaded your results you must do the following things:
First you must replace every instance of the open liberty version string with the exact version of the image you are verifying. E.G. I had to replace `24.0.0.9-beta` with `24.0.0.9-beta-cl240820240709-0302`. 
- Always get the version number from the release team.
- Do not forget to update the file name as well as the file contents.

Next look for the heading `Product Name, Version and download URL (if applicable)`, beneath that update the link to wherever the release team have put a long lasting copy of the version you are certifying.
Upload Your Results
Your processed adoc files must be uploaded to https://github.com/OpenLiberty/certifications. See https://github.com/OpenLiberty/certifications/blob/prod/README.md for the multi-step process to do so.

# Creating A Personal Build to Get The Right Tck
If OpenLiberty does not yet run the right versions of the TCK you will need to complete these steps.
Create an open liberty branch.
Open io.openliberty.microprofile.something.x.x_fat_tck/public/tckRunner/tck/pom.xml
If the version of the TCK you wish to run is in maven central set the correct version numbers.
If it is not in maven central you will also have to add a repository statement pointing to where it is. For example: 
``` 
    <repositories>
        <repository>
            <id>sonatype</id>
            <name>sonatype repository with the staged version of the tcks</name>
            <url>https://oss.sonatype.org/content/repositories/orgeclipsemicroprofile-1705/</url>
        </repository>
    </repositories>
```
If you have added an extra repository you will also have to edit `fattest.simplicity/componenttest/topology/utils/tck/settings.xml`. Look for the element `<mirrorOf>`, and add an extra entry in the format : `!<id from the repository you’re adding to pom.xml>`. 
For example, here is how mine looked: `<mirrorOf>!sonatype,!central,!central-mirror,!plugin-central-mirror,external:*</mirrorOf>`