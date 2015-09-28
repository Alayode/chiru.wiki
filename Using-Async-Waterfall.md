For more info on this module please go to this links below:
https://www.npmjs.com/package/async-waterfall
https://github.com/caolan/async

async is a utility module which provides straight-forward, powerful functions for working with asynchronous JavaScript. Although originally designed for use with Node.js and installable via npm install async, it can also be used directly in the browser.



I am using async.waterfall to manage multiple asynchronous operations. Here is how it works:

* Get the Show ID given the Show Name and pass it on to the next function.
* Get the show information using the Show ID from previous step and pass the new show object on to the next function.
* Convert the poster image to Base64, assign it to show.poster and pass the show object to the final callback function.

* Save the show object to database.

`async.waterfall([`
    `function(callback) {`
      `request.get('http://thetvdb.com/api/GetSeries.php?seriesname=' + seriesName, function(error, response, body) {`
        `if (error) return next(error);`
        `parser.parseString(body, function(err, result) {`
          `if (!result.data.series) {`
            `return res.send(404, { message: req.body.showName + ' was not found.' });`
          `}`
          `var seriesId = result.data.series.seriesid || result.data.series[0].seriesid;`
          `callback(err, seriesId);`
        `});`
      `});`
    `},`
    `function(seriesId, callback) {`
      `request.get('http://thetvdb.com/api/' + apiKey + '/series/' + seriesId + '/all/en.xml', function(error, response, body) {`
        `if (error) return next(error);`
        `parser.parseString(body, function(err, result) {`
          `var series = result.data.series;`
          `var episodes = result.data.episode;`
          `var show = new Show({`
            `_id: series.id,`
            `name: series.seriesname,`
            `airsDayOfWeek: series.airs_dayofweek,`
            `airsTime: series.airs_time,`
            `firstAired: series.firstaired,`
            `genre: series.genre.split('|').filter(Boolean),`
            `network: series.network,`
            `overview: series.overview,`
            `rating: series.rating,`
            `ratingCount: series.ratingcount,`
            `runtime: series.runtime,`
            `status: series.status,`
            `poster: series.poster,`
            `episodes: []`
          `});`
          `_.each(episodes, function(episode) {`
            `show.episodes.push({`
              `season: episode.seasonnumber,`
              `episodeNumber: episode.episodenumber,`
              `episodeName: episode.episodename,`
              `firstAired: episode.firstaired,`
              `overview: episode.overview`
            `});`
          `});`
          `callback(err, show);`
        `});`
      `});`
    `},`
    `function(show, callback) {`
      `var url = 'http://thetvdb.com/banners/' + show.poster;`
      `request({ url: url, encoding: null }, function(error, response, body) {`
        `show.poster = 'data:' + response.headers['content-type'] + ';base64,' + body.toString('base64');`
        `callback(error, show);`
      `});`
    `}`
  `], function(err, show) {`
    `if (err) return next(err);`
    `show.save(function(err) {`
      `if (err) {`
        `if (err.code == 11000) {`
          `return res.send(409, { message: show.name + ' already exists.' });`
        `}`
        `return next(err);`
      `}`
      `res.send(200);`
    `});`
  `});`
`});`




