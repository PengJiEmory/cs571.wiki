A method that returns the argument candidates of the predicate using the higher-order pruning. 

***
```
package edu.emory.mathcs.nlp.component;

import edu.emory.mathcs.nlp.component.dep.DEPNode;
import edu.emory.mathcs.nlp.component.util.node.NLPNode;

import java.util.*;

/**
 * Created by Peng on 11/2/15.
 */
public class SemanticRoleLabeling {
    public List<NLPNode> getArgumentCandidateList(NLPNode[] nodes, int predicateID)
    {
        // TODO: return argument candidates using the higher-order pruning.

        List<NLPNode> candidates = new ArrayList<>();

        // TODO: link following DEPNode to nodes[predicatedID]

        DEPNode depnode = new DEPNode();

        // add the dependents of all ancestors
        Set<DEPNode> ancestors = depnode.getAncestorSet();
        for (DEPNode dep : ancestors) {
            candidates.addAll(dep.getDependentList());
        }

        // add all descendants
        List<DEPNode> children = depnode.getDependentList();
        while (children != null) {
            candidates.addAll(children);
            List<DEPNode> grandchildren = new ArrayList<>();
            for (DEPNode dep : children) {
                grandchildren.addAll(dep.getDependentList());
            }
            children = grandchildren;
        }

        return candidates;
    }
}
```