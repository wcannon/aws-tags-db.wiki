Welcome to the aws-tags-db wiki!

The overall goal is to have a very efficient low-latency lookup database for information about aws resources

The plan:
  Given: a list of aws resource types
  
  Get a list of all aws regions
  For each region
  Iterate through the instances of that resource type and...
  Obtain information about the resource (especially tags) and store in a local database, along with last update

  Also to support:
  Very fast lookups of data
  If data is not found - attempt to retrieve the data "instantly"
  Create a way to update the database on a schedule (adding new resources, removing ones that no longer exist)
  
Resources of immediate interest:  elb, alb, asg, ec2 
