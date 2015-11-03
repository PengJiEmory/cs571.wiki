A method that returns the argument candidates of the predicate using the higher-order pruning. 

***
```
import edu.emory.mathcs.nlp.emorynlp.component.node.NLPNode;
import java.util.*;

public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
{
    // TODO: return argument candidates using the higher-order pruning.

    List<NLPNode> candidates = new ArrayList<>();

    NLPNode predicate = nodes[predicateID];

    // add the dependents of all ancestors
    Set<NLPNode> ancestors = predicate.getAncestorSet();
    for (NLPNode node : ancestors) {
        List<NLPNode> dependents = node.getDependentList();
        for (NLPNode dependent : dependents) {
            if (ancestors.contains(dependent) || dependent.equals(predicate)) {
                continue;
            }
            candidates.add(dependent);
        }
    }

    // add all descendants
    List<NLPNode> children = predicate.getDependentList();
    while (children.size() > 0) {
        candidates.addAll(children);
        List<NLPNode> grandchildren = new ArrayList<>();
        for (NLPNode child : children) {
            grandchildren.addAll(child.getDependentList());
        }
        children = grandchildren;
    }

    return candidates;
}
```