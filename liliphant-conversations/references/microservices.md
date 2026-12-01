# When conversations are spread over several services

Common shape: a chat service holds conversations and messages, a user/account service holds
people, a file service or bucket holds attachments, and events go over a queue or webhooks.

## Find the pieces

1. **Messages**: which service owns them, and how to read one conversation's messages in order.
2. **People**: which service turns a sender id into a name, email and role (agent, customer, bot).
3. **Files**: how to turn a stored file (key, media id) into an https link that works for 24
   hours. If signing is another service's API, call it from the sender for each file.
4. **The closed moment**: which service publishes it (event name, topic, webhook), or confirm
   there is none.

If one of these lives in a repository you cannot see, do not guess its API. Ask the developer
to open that repository too, or to point you at its API description. Write down what you were
told in the converter's comments.

## Where the converter goes

Put it in the service that sees the closed moment (or the new-message event), as a background
consumer of that event. It:

1. loads the conversation and its messages (one call or query, not one per message);
2. loads every sender in one batch from the people service;
3. makes the file links;
4. builds the body with the pure converter function;
5. sends it, with retries as in SKILL.md step 5.

Keep the Liliphant client (key, URL, retries) in one small module. Keep the side rules in the
converter, not spread over services.

## What a person must do

These cannot be done by the AI tool alone; list them for the developer at the end:

- answer the two must-ask questions (sides, the closed moment);
- create the Liliphant keys and put them in the secret store of the service that sends;
- give the sending service access to the people and file services if it does not have it;
- review and deploy;
- watch the first real conversation arrive (`GET /api/v1/conversations/{id}`).
