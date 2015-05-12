    var _ = require("underscore");
Search word generation for class "Poster": <br>
    Parse.Cloud.beforeSave("Poster", function(request, response) {
        var poster = request.object;
        var fn = "";
        var ln = "";
        var ins = "";
        var author = poster.get("author");
        author.fetch({
            success: function(author) {
                fn = author.get("first_name");
                ln = author.get("last_name");
                ins = author.get("institution");
                var toLowerCase = function(w) { return w.toLowerCase(); };
                var stopWords = ["the", "in", "and"]
                var word_desc = poster.get("description").split(/\b/);
                word_desc = _.map(word_desc, toLowerCase);
                word_desc = _.filter(word_desc, function(w) { return w.match(/^\w+$/) && ! _.contains(stopWords, w); });
                var word_name = poster.get("name").split(/\b/);
                word_name = _.map(word_name, toLowerCase);
                word_name = _.filter(word_name, function(w) { return w.match(/^\w+$/) && ! _.contains(stopWords, w); });
                var fname = fn.split(/\b/);
                fname = _.map(fname, toLowerCase);
                fname = _.filter(fname, function(w) { return w.match(/^\w+$/) && ! _.contains(stopWords, w); });
                var lname = ln.split(/\b/);
                lname = _.map(lname, toLowerCase);
                lname = _.filter(lname, function(w) { return w.match(/^\w+$/) && ! _.contains(stopWords, w); });
                var inst = ins.split(/\b/);
                lname = _.map(lname, toLowerCase);
                lname = _.filter(lname, function(w) { return w.match(/^\w+$/) && ! _.contains(stopWords, w); });
                var w1 = word_desc.concat(word_name);
                var w2 = w1.concat(fname);
                var w3 = w2.concat(lname);
                var w4 = w3.concat(inst);
                var words = w4;
                words = _.uniq(words);
                poster.set("words", words);
                response.success();
            }
        });
    });
  
