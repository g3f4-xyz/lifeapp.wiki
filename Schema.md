Zasady dotyczące implementacji schemy GraphQL:
1. Każdy element schemy, który jest wyodrębniany do oddzielnego pliku nazywa się tak samo jak ten element w schemie (atrybut `name`).
2. Każde użycie poniższych funckji z biblioteki graphql-js i graphql-relay generuje nowy plik:
* new GraphQLInputObjectType
* mutationWithClientMutationId