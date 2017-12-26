AwsManager uses two authentication methods in Amazon:
* **Profiles** (recommended) - Access keys setted in config file: `~/.aws/credentials` (or using `aws configure`). [Read more](http://docs.aws.amazon.com/es_es/cli/latest/userguide/cli-chap-getting-started.html).
* **Access-Keys** - If you do not use profiles, you can also use the access codes.


# Authorization
```
import AwsManager

awsm = AwsManager('eu-central-1')
```
#### Params:

 * **region** (str): **[REQUIRED]** RegionName. 
 * **profile** (str): Name of the profile established in the config file ~/.aws/credentials.
 * **access_key** (str): Access key of your AMI user.
 * **secret_key** (str): Secret key of your AMI user.

#### Sample syntax:
```
awsm = AwsManager('eu-central-1', 'default')
```