Welcome to the koauth Q&A or FAQ!

* I want to use MySQL database for storing client credentials, can you assist me on how to achieve that?

You'll have to implement this Persistence trait. You'll write how you read and write to MySQL. The definition and description of what the methods should do is pretty self-describing in the naming and comments.
Then you'll plug it into your Provider like this:

val ec = ExecutionContext.Implicits.global
val provider = ProviderServiceFactory.createProviderService(new MySQLPersistence(ec), ec)

* I want to use database persistence rather than InMemoryPersistence.

InMemoryPersistence is not for production use. It's just a demo. You'll lose everything at a restart. Yes, use a database.

* What should i define or create in my table if I want to use OAuth 1.0a using MySQL?

You can take an example from the InMemoryPersistence class and PersistenceEntities.scala source file about how you should define the tables. You'll see collections like consumers, requestTokens, accessTokens and nonces there.
a table named Consumer with columns: consumerKey, consumerSecret, Username
a table named let's say Nonce with the columns: Nonce, ConsumerKey, Token, all as strings.
a table named RequestToken with the columns: ConsumerKey, RequestToken, RequestTokenSecret, Callback, Verifier, all defined as string types.
a table named AccessToken with the columns: ConsumerKey, AccessToken, AccessTokenSecret, Username
Along these fields you will probably need others like Id and Date but it's not required for this library.

There's also pre-written test for you to verify your implementation of Persistence is in the right way. It's called PersistenceSpec, it's in the readme how do you define a test class just to point it to the right implementation and you're ready to go, test it:
class YourPersistenceSpec extends PersistenceSpec(
  new YourPersistence(ExecutionContext.Implicits.global)) 

* Is there any function or mechanism in your code that i can use to generate access token

There is a token generator named DefaultTokenGenerator. Check out the object. It can do token and secret, verifier and nonce. 

* Is there any mechanism to recreate or regenerate access token once it expires?

In this library there's no mechanism to expire tokens. However in OAuth 1.0a there's no need to expire access tokens after time. I mean it's not usually a use case. It's different than than OAuth 2 where they usually expire tokens after time.

Request tokens you could expire after time, because they are just part of the process of acquiring access token so they usually should not stay active for more than an hour or a day. So that part, if you would like, you'll have to implement yourself. If you want to expire your tokens you will have to save their creation date along in those tables, check from time to time which token is old enough, and delete them. Then your user will lose access, and they will have to be notified or they have to find out themselves that they need to acquire a new token.  