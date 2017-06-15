<table><tr><td>Path</td><td>Method</td><td>Summary</td></tr><tr><td>/events</td><td>GET</td><td>All events</td></tr><tr><td>/events/{event_id}/participants</td><td>GET</td><td>Get all the participants of an event</td></tr><tr><td>/events/{event_id}/participants/{participant_id}</td><td>GET</td><td>Get a participant of an event</td></tr><tr><td>/events/{event_id}/team/{team_id}</td><td>GET</td><td>Team of an event</td></tr><tr><td>/events/{event_id}/teams</td><td>GET</td><td>Get the teams participating to an event</td></tr><tr><td>/events/{event_id}/tournament/{tournament_id}</td><td>GET</td><td>Get a tournament</td></tr><tr><td>/events/{event_id}/tournament/{tournament_id}/{group_match_id}</td><td>GET</td><td>Get a pool</td></tr><tr><td>/events/{event_id}/tournaments</td><td>GET</td><td>Get the tournaments of an event</td></tr></table>

For further detail you can, paste the content of [this file](https://github.com/CPNV-ES/Joutes/blob/master/wiki/api.yaml) in [here](http://editor.swagger.io/#!/)

# Dingo
So we could easily set up an api we've decided to use [dingo api](https://github.com/dingo/api).  

_The Dingo API package is meant to provide you, the developer, with a set of tools to help you easily and quickly build your own API. While the goal of this package is to remain as flexible as possible it still won't cover all situations and solve all problems._

To be able to use dingo, we had to register it in the `config/app.php` file.  
```php
'providers' => [
    Dingo\Api\Provider\LaravelServiceProvider::class
]
```

## Configuration
by default, dingo doesn't use laravels model `not found exception`, it uses symfonys. We had to configure it in `app/provider/ApiServiceProvider.php`.
```php
app('Dingo\Api\Exception\Handler')->register(function (ModelNotFoundException $exception) {
    throw new NotFoundHttpException($exception->getMessage() ,$previous = $exception);
});
```

You then need to change the  `routes/api.php` file so any request the api will be handled by dingo.
```php
$api = app('Dingo\Api\Routing\Router');

$api->version('v1', function ($api) {
    # Your routes will go here ....
});
```
## Transformers
Our api needed to return specific formats, and doing it by hand can be quite tedious. Thats were transformers come in handy. To use them we had to configure them in `app/provider/ApiServiceProvider.php`.

```php
app('Dingo\Api\Transformer\Factory')->setAdapter(function ($app) {
    $fractal = new \League\Fractal\Manager;
    $fractal->setSerializer(new \App\Http\Response\NoDataArraySerializer);
    return new \Dingo\Api\Transformer\Adapter\Fractal($fractal);
});
```
### Usages
To create a new transformer in `app/Http/Response/Transformers/`. They should have the following structure :
```php
namespace App\Http\Response\Transformers;

use App\Tournament;
use League\Fractal\TransformerAbstract;

class TournamentTransformer extends TransformerAbstract
{
    public function transform(Tournament $tournament) {
        # Here you'll specify the structure you want to return
        return [
            'id'     => (int) $tournament->id,
            'name'   => (string) $tournament->name,
            'sport'  => (string) $tournament->sport->name,
            'place'  => '',
            'winner' => [],
            'second' => [],
            'third'  => [],
        ];
    }
}
```

Your controllers will return something like this :
```php
$this->response->collection($participants, new ParticipantTransformer, ['key' => 'participants']);
```
or  
```php
$this->response->item($participant, new SingleParticipantTransformer, ['key' => 'participant']);
```

for any more information please refer to dingos wiki [dingos wiki](https://github.com/dingo/api/wiki).