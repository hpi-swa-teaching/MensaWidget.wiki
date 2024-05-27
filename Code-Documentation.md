# Code Documentation
## MWApiWrapper Documentation

### Class Methods

#### `baseEndpoint`
Returns the base URL for the OpenMensa API.

#### `mealsPostfix`
Returns the postfix URL for fetching meals, with placeholders for canteen ID and date.

### Instance Methods

#### `getMealsFrom:on:`
Fetches the meals from `openmensa.org` for a specified canteen on a specified date. Both parameters should be strings, and the date needs to be formatted as 'YYYY-MM-DD'. The return type is a JSON string.

### Tests

#### `testApiCallWithInvalidUrl`
Tests the API call with an invalid URL. Asserts that the response is empty or an network error occurred.

#### `testApiCallWithValidUrl`
Tests the API call with a valid URL. Asserts that the response from 'MWApiWrapper' matches the expected content from the unwrapped call or an network error occurred.

## MWParser Documentation

### Class Methods

### Instance Methods

### Tests

## MWDataGettingWrapper Documentation

### Class Methods

### Instance Methods

### Tests

## MWFrame Documentation

### Instance Methods 

#### `initialize`

This is a method that allows on instance creation assembling all the neccesary parts.

#### `createFrame`

It assembles all parts of the frame itself providing position, extend and other important information.

#### `addText`

This adds a TextMorph displaying the text Lunchtime as a placeholder for the actual meal information and adds it as PaneMorph.

### Tests

#### `testContent`
Tests that the Frame has Panemorphs, to make sure it has some sort of content.

#### `testCorrectSubclass`
Tests that the Frame as a class is the subclass of a PluggableSystemWindow as it sould be.

#### `testCorrectTitle`
Tests that the Frame has the right title, being "Mensa Widget".

#### `testOpened`
Tests the Frame one two things. First it test that is has been opened in the world and therefore visible. Secondly it test that it is opened and not collapsed on the side.

#### `testSize`
Tests that the Frame is not bigger initialy than the world it is in.

## MWMeals Documentation

### Class Methods

### Instance Methods

### Tests

## MWCanteens Documentation

### Instance Variables

#### `id`
The canteen id as a string correlation to the id at the endpoint.

#### `name`
The canteen name in german.

#### `date`
The date where the following meals for this canteen are available as a string in the format yyyy-mm-dd.

#### `meals`
A OrderedCollection of meals that are available aat the specified day at this canteen.

### Class Methods

#### `canteenDict`
Returns a dictionary with canteen id strings as keys and corresponding canteen name strings as values.

### Instance Methods

#### `todaysMeals`
Returns a Collection of CanteenObjects that are filled in with id, name, date and meals using the date of today and all in the dict, that is stored classside, canteenids. It works by unsing the MWParser and MWApiWrapper look there for more documentation.

### Tests

#### `testSize`
It test that the Collection returned by todaysMeals is equal to the size of the keys in the dict stored classside.

#### `testCollectionClasses`
It test that all objects in the Collection returned by todaysMeals are of the MWCanteen class.

#### `testCollectionClasses`
It test that all objects in the Collection returned by todaysMeals have data filled in an no field is nil.