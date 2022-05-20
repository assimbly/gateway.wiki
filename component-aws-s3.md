The **AWS S3 component** passes a storage object to or extracts a storage object from a **S3 Bucket** in AWS cloud.

## Path

**Name of a S3 Bucket**

Note: There are besides the bucketname some common options.

### Path Examples

For an S3 bucket named 'csvshare', just enter 'csvshare'. However to give a bucket an unique name its often prefixed by the customer organisation and environment e.g., `nl-company-prod-csvshare`.

### Screenshot:

![To-Endpoint-AWS-S3](https://github.com/assimbly/documentation/blob/master/components/aws-s3/To-Endpoint-AWS-S3.JPG)

## Common options

When the target EC2 enviroment does not reside in a default region, you have to specify a mandatory Bucket option as follows:

**region**=`<region in a so called capitalized enum value notation>` e.g. region=EU_WEST_1

User access key and secret key credentials:

**accesskey**=`<S3 user access key>`

**secretkey**=`<S3 user secret key>`

You may need to add the Bucket name parameter mentioned options, to both **From** and **To** endpoints, when working with both local EC2 and remote EC2 cloud environments.

S3 Endpoint:
![From endpoint sample config](https://github.com/assimbly/documentation/blob/master/s3ToFile.2.13dec2019.DHardjo.PNG)

### Headers

Typically, you will need this S3 endpoint config for a S3 to File integration flow in Assimbly, as can be seen from the 2 following screenshots:

S3 Endpoint file header details for To File component downstream:
![From endpoint sample header config](https://github.com/assimbly/documentation/blob/master/s3ToFile.header.1.13dec2019.DHardjo.PNG)

For all elaborate Camel options, see [Camel documentation](https://camel.apache.org/components/latest/aws-s3-component.html)