The **AWS S3 component** passes a storage object to or extracts a storage object from a **S3 Bucket** in AWS cloud.

Note: we outline a fast credentials config style which is not recommended, followed by a more elaborate credentials config style which seems to be the more preferred best practice to avoid plain text display of confidential S3 user credentials.

## URI

Mandatory main input is:

**Name of S3 Bucket**

together with mostly a mandatory region option, as explained below.

## URI Examples

for an S3 bucket named 'csvshare', do not just enter 'csvshare', but rather a unique name prefixed by the customer organisation and department DNSname prefix e.g., `nl-caesar-syntergration-prod-csvshare-resource-01`

## Bucket endpoint options

`<<TODO>>`

## Services

In order to make a custom S3 Bucket endpoint you might first consider to achieve customization via a service of type "[AWS S3 bucket](https://github.com/assimbly/gateway/wiki/service-aws-s3)". This service might be required.

## Common options (Bucket endpoint options)

When the target EC2 enviroment does not reside in a default region, you have to specify a mandatory Bucket option as follows:

**region**=`<region in a so called capitalized enum value notation>` e.g.,

region=EU_WEST_1

Fast, insecure method of S3 user access key and secret key credentials:

**accesskey**=`<S3 user access key>`

**secretkey**=`<S3 user secret key>`

You may need to add the Bucket name parameter mentioned options, to both **From** and **To** endpoints, when working with both local EC2 and remote EC2 cloud environments.

**From** endpoint _options_ and _header_ data:

Typically, you will need this S3 endpoint config for a S3 to File integration flow in Assimbly, as can be seen from the 2 following screenshots:

S3 Endpoint:
![From endpoint sample config](https://github.com/assimbly/documentation/blob/master/s3ToFile.2.13dec2019.DHardjo.PNG)

S3 Endpoint file header details for To File component downstream:
![From endpoint sample header config](https://github.com/assimbly/documentation/blob/master/s3ToFile.header.1.13dec2019.DHardjo.PNG)


**To** endpoint _options_ and _header_ data:

S3 Endpoint:
![From endpoint sample config](https://github.com/assimbly/documentation/blob/master/fileToS3.2.13dec2019.DHardjo.PNG)

S3 Endpoint file header details for From File component upstream: 1/2:
![From endpoint sample header 1/2 config](https://github.com/assimbly/documentation/blob/master/fileToS3.header.1.13dec2019.DHardjo.PNG)

S3 Endpoint file header details for From File component upstream: 2/2:
![From endpoint sample header 1/2 config](https://github.com/assimbly/documentation/blob/master/fileToS3.header2.1.13dec2019.DHardjo.PNG)

For all elaborate Camel options, see
[Camel documentation](https://camel.apache.org/components/latest/aws-s3-component.html)