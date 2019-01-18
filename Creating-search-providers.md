```
<?php namespace App\SupportedApps\NZBHydra;

class NZBHydra extends \App\SupportedApps implements \App\SearchInterface {

    public $var = 'q'; // get or post
    public $type = 'local'; // Whether to go to the external site or display results locally

    public function getResults()
    {
        
    }

}
```