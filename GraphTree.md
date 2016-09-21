# GraphTree

## GraphTree 
 - Contains list of GraphNode
 - Has Id
 - Can add node to itself and can remove node back
 - Can connect two nodes and can remove this connection
 - Can be cycle, looped, non-connectivly or nothins of it. This sets up with State property
 - Can check, is it cycle, is it looped or is it non-connectivly

## GraphNode
 - Can be alone or can belong to a graph
 - Has protected internal Color. GraphTree can change color of all it's node with protected internal SetColor(GraphNodeColor color) method
 - Contains a list of children of this node. If GraphTree can not be cycle, children doesn't know about parents. Is GraphTree can be cycle, every child in its children list have parent as a child
 - Can connects and disconnects with other node with protected methods
 - Have body

#### About GraphNode body.

This is a place for all your stuff. If you writing achivement tree, write something like this:

```csharp
public class AchivementNode : GraphNode<AchivementBody>
{ ... }

public class AchivementBody
{
    public string Text {get;set;}
    public int Point {get;set;}
}
```

This arch design allows you to use all graph's methods without casting nodes on the one hand, but on the other it allows you to have all your data in a node.

#### About generic parameter

You will create graph tree like ``GraphTree<GraphNode<int>,int> graph = new GraphTree<GraphNode<int>, int>();``. The last generic parameter represents node body type. The first one represents type of graph node, that also has _the same_ body type.

If you try to write something like ``GraphTree<GraphNode<int>, double> graph = new GraphTree<GraphNode<int>, double>();``, you will have error ``CS0311: The type 'SandS.Algorithm.Library.GraphNamespace.GraphNode<int>' cannot be used as type parameter 'TGraphnode' in the generic type or method 'GraphTree<TGraphnode, TBody>'. There is no implicit reference conversion from 'SandS.Algorithm.Library.GraphNamespace.GraphNode<int>' to 'SandS.Algorithm.Library.GraphNamespace.GraphNode<double>'``.

So, beware: this types have to be same.

==

Example of graph usage:

```csharp
GraphTree<GraphNode<int>,int> graph = new GraphTree<GraphNode<int>, int>();

GraphNode<int> one = new GraphNode<int>(1);
GraphNode<int> two = new GraphNode<int>(2);
GraphNode<int> three = new GraphNode<int>(3);
GraphNode<int> four = new GraphNode<int>(4);
GraphNode<int> five = new GraphNode<int>(5);
GraphNode<int> six = new GraphNode<int>(6);
GraphNode<int> seven = new GraphNode<int>(7);
GraphNode<int> eight= new GraphNode<int>(8);

graph.AddNode(one);
graph.AddNode(two);
graph.AddNode(three);
graph.AddNode(four);
graph.AddNode(five);
graph.AddNode(six);
graph.AddNode(seven);
graph.AddNode(eight);

graph.Connect(one, two);
graph.Connect(two, three);
graph.Connect(three, four);
graph.Connect(three, five);

// 1
// |
// 2
// |
// 3---
// |  |
// 4  5

graph.State |= GraphState.CanBeCycle;

graph.Connect(four,five);
graph.Connect(four,six);
graph.Connect(three, seven);
graph.Connect(seven, eight);

// 1
// |
// 2
// |
// 3------7
// |  |   |
// 4--5   8
// |
// 6

graph.State |= GraphState.CanBeLooped;

graph.Connect(six,six);

// 1
// |
// 2
// |
// 3------7
// |  |   |
// 4--5   8
// |
// 6--
// | |
// ---

graph.State |= GraphState.CanBeNonConnectivly;

GraphNode<int> anotherone = new GraphNode<int>(1);
GraphNode<int> anothertwo = new GraphNode<int>(2);
GraphNode<int> anotherthree = new GraphNode<int>(3);

graph.AddNode(anotherone);
graph.AddNode(anothertwo);
graph.AddNode(anotherthree);

graph.Connect(anotherone, anothertwo);
graph.Connect(anothertwo, anotherthree);
graph.Connect(anotherthree, anotherone);

// 1                 1\
// |                 | 3
// 2                 2/
// |
// 3------7
// |  |   |
// 4--5   8
// |
// 6--
// | |
// ---

Console.WriteLine(graph.IsRouteBetween(one, six)); // true
Console.WriteLine(graph.IsRouteBetween(one, anotherone)); // false
```