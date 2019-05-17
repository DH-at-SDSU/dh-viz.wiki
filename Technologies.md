# React
## What is React?
* React is a front-end web framework for creating interactive UIs for applications that centers around the use of **components**.
* React operates on a virtual DOM rather than the browser's actual DOM, meaning it resolves changes on the webpage in memory before determining where to change it on the actual webpage, making it so we don't have to refresh the entire webpage every time something changes.
* The component feature allows for a great degree of flexibility when writing code and allows for frequent reuse.

## Learning React
React assumes a basic comprehension of HTML and CSS, as well as JavaScript.
* [React documentation](https://reactjs.org/)
* [React.js Tutorial](https://reactjs.org/docs/getting-started.html)
* [Mark Erikson's Compendium of React and Redux](https://github.com/markerikson/react-redux-links)

# AWS
## What is AWS?
> AWS is a subsidiary of Amazon that provides on-demand cloud computing platforms to individuals, companies and governments, on a metered pay-as-you-go basis. In aggregate, these cloud computing web services provide a set of primitive, abstract technical infrastructure and distributed computing building blocks and tools. - Wikipedia
* AWS provides a wide variety of cloud services that this app employs to have a convenient way in order to perform services such as hosting, content storage, database querying, and authentication.
* AWS is wholly managed through the AWS Console, which serves as a central hub across all services across a variety of regions around the world; in this project all services are under AWS's us-west-2 primary server, or the Oregon area.
* In particular, the AWS services we will be touching on are:
   * [Amplify](https://aws-amplify.github.io/)
   * [Cognito](https://aws.amazon.com/cognito/)
   * [DynamoDB](https://aws.amazon.com/dynamodb/)
   * [Lambda](https://aws.amazon.com/lambda/)
   * [API Gateway](https://aws.amazon.com/api-gateway/)
      * It is important to note certain AWS services may use other services not listed here, since certain AWS services 
        are vehicles for abstractions for other services.