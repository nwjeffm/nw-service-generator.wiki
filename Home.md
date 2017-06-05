## Welcome to NW Service Generator wiki!

This package allows you to generate Services in a breeze.

### Requirements:
+ Laravel >= 5.3

***
### Installation:
#### Step 1: Composer
`composer require "nwjeffm/nw-repository-generator:1.1.x-dev"`

#### Step 2: Add the Service Provider
`NWJeffM\Generators\GeneratorsServiceProvider::class`

#### Step 3: Publish the configuration file
`php artisan vendor:publish`

This will add a _repository.php_ file inside the app directory.
***
### Sample usage:

`php artisan make:repository User`

This will generate a Users service file

### Available options:

`--dir=`

Create the service file inside a directory

`--i`

Create a service with interface file

`--interface=`

Create a service with custom interface file name




