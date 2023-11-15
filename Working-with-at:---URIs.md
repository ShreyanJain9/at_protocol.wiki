## What is an at:// URI?

Read about them at the ATProto [docs](https://atproto.com/specs/at-uri-scheme).

## How do you work with them in Ruby?

Ruby's built-in `URI` module will not work with the AT URI scheme, as it interprets the `:`s in DIDs as separating the hostname and port. Thus, this gem provides a specialized struct for working with them, at `ATProto::AtUri`. The struct currently contains three fields and their readers - `#repo`, `#collection`, and `#rkey`. Collection and RKey are both optional, but Repo is not. 

While `#repo` can technically be either a handle or a DID, I strongly recommend DIDs. The `ATProto::AtUri()` helper method resolves handles to their DIDs when creating the instance. 

It also allows including `query` and `fragment` fields, although they are currently not permitted by the AT Protocol. 

`ATProto::AtUri()` is also a helper method to convert strings in the `at://<did_or_handle>/<collection>/<rkey>` format to an instance of `ATProto::AtUri`. It can also convert `https://bsky.app` urls for posts and profiles. 

<!-- todo add examples --!>