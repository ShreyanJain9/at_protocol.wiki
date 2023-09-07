When performing a large batch of Create-Update-Delete operations on records in an ATProto Repo, your PDS will provide the XRPC endpoint `com.atproto.repo.applyWrites`. This `at_protocol` gem provides some convenience methods for working with batch operations, and these will probably even be the easiest way to perform individual operations. 

To get an array of `ATProto::Writes::Write` objects, you can use the class method `ATProto::Writes.generate`:

```ruby

require 'at_protocol'

writes_array = ATProto::Writes.generate do
   create({ :the=>"hash", :of=>"the", :record=>"you", :want=>"to create" }) 
   # you just need the raw value of the record. Include the "$type" field so the gem can infer the collection. 
   # it doesn't matter if you use symbols or strings, but I prefer symbols
   update(ATProto::AtUri("an imaginary at:// uri"), {:raw=>"hash", :of=>"record"}) 
   delete(ATProto::AtUri("another at:// uri"))
end

```

You can use this array using the `ATProto::Writes` class. This is just a strongly-typed container for your array of writes, as well as a `ATProto::Session` object and (for now) an `ATProto::Repo` object. 

```ruby
sess = ATProto::Session.new(ATProto::Credentials.new(ENV["BSKY_USERNAME"], ENV["BSKY_PASSWORD"], "https://pds.example.com"))
rep = ATProto::Repo.new(sess.did, sess.pds)
writes = ATProto::Writes.new(repo: rep, session: sess, writes: writes_array) 
# now to apply the writes, you just use..
writes.apply #=> 200 (hopefully)
# in the example above it would obviously fail since all the data is invalid
``` 

You can also take an individual write operation and run it by itself:

```ruby

write = writes_array[0]
sess.then(&write)

```

The `ATProto::Writes::Write#to_proc` method gives you a proc that takes a session as its argument and then runs the operation. For a create or update, it should return an `ATProto::Record::StrongRef` with the resulting at:// uri and CID. For a delete, it will return a 200 if the operation succeeded. I have no idea what happens if it fails yet.

More docs coming soon!