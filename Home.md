## Welcome to NW Service Generator wiki!

This package allows you to generate Services in a breeze.

### Requirements:
+ Laravel >= 5.3

### Usage:
***
#### Step 1: Install using Composer
`composer require "nwjeffm/nw-repository-generator:1.1.x-dev"`

#### Step 2: Add the Service Provider
`NWJeffM\Generators\GeneratorsServiceProvider::class`

#### Step 3: Publish the configuration file
`php artisan vendor:publish`

A _repository.php_ will be generated inside your config directory. It contains the directory name for your Services and Repositories.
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




