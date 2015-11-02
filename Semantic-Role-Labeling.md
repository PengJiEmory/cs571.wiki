A method that returns the argument candidates of the predicate using the higher-order pruning. 

***
```
package edu.emory.mathcs.nlp.emorynlp.srl;

import edu.emory.mathcs.nlp.emorynlp.component.node.NLPNode;
import java.util.*;

/**
 * Created by Peng on 11/2/15.
 */

public class SemanticRoleLabeling {
    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
    {
        // TODO: return argument candidates using the higher-order pruning.

        List<NLPNode> candidates = new ArrayList<>();

        NLPNode predicate = nodes[predicateID];

        // add the dependents of all ancestors
        Set<NLPNode> ancestors = predicate.getAncestorSet();
        for (NLPNode node : ancestors) {
            candidates.addAll(node.getDependentList());
        }

        // add all descendants
        List<NLPNode> children = predicate.getDependentList();
        while (children.size() > 0) {
            candidates.addAll(children);
            List<NLPNode> grandchildren = new ArrayList<>();
            for (NLPNode dep : children) {
                grandchildren.addAll(dep.getDependentList());
            }
            children = grandchildren;
        }

        return candidates;
    }
}
```