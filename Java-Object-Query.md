

```java

package example;

import com.db4o.cs.*;
import com.db4o.query.Predicate;
import java.io.File;
import java.util.List;

public class db4odemo {

    public static class Node {

        public String name;
        public Node Left;
        public Node Right;
    }

    public static void main(String[] args) {

        String dbname = "/tmp/node.j.db";
        new File(dbname).delete();

        var cfg = Db4oClientServer.newServerConfiguration();

        cfg.common().objectClass(Node.class).cascadeOnActivate(true);
        cfg.common().objectClass(Node.class).cascadeOnUpdate(true);
        cfg.common().objectClass(Node.class).cascadeOnDelete(true);
        cfg.common().objectClass(Node.class).callConstructor(true);
        try (var server = Db4oClientServer.openServer(cfg, dbname, 0)) {

            try (var oc = server.openClient()) {
                Node root = new Node();
                root.name = "Root";

                root.Left = new Node();
                root.Left.name = "Left";

                root.Right = new Node();
                root.Right.name = "Right";

                root.Right.Right = new Node();
                root.Right.Right.name = "Right.Right";
                oc.store(root);
                oc.commit();
            }

            //Query non-default value
            try (var oc = server.openClient()) {
                Node qo = new Node();
                qo.name = "Root";
                var ns = oc.queryByExample(qo);
                var root = ns.next();
                System.out.println(root.Right.Right.name);
            }

            //Use Native Query, recommended
            try (var oc = server.openClient()) {
                List<Node> ns = oc.query(new Predicate<Node>() {
                    @Override
                    public boolean match(Node n) {
                        return n.name.equals("Root");
                    }
                });
                Node root = ns.get(0);
                System.out.println(root.Right.Right.name);
            }
            try (var oc = server.openClient()) {
                List<Node> ns = oc.query(new Predicate<Node>() {
                    @Override
                    public boolean match(Node n) {
                        return n.name.equals("Right.Right");
                    }
                });
                Node r_r = ns.get(0);
                System.out.println(r_r.name);
            }
            // S.O.D.A. not recommended, dynamic program
            try (var oc = server.openClient()) {
                var q = oc.query();
                q.constrain(Node.class);
                q.descend("name").constrain("Root").equal();
                var ns = q.execute(Node.class);
                for (var n : ns) {
                    n.Right.Right.name += ".Update";
                    oc.store(n);
                }
                oc.commit();
            }
            //Use Complex Native Query
            try (var oc = server.openClient()) {
                List<Node> ns = oc.query(new Predicate<Node>() {
                    @Override
                    public boolean match(Node n) {
                        return n.name.compareTo("Right.Right") > 0
                                && n.name.length() > "Root".length();
                    }
                });
                Node r_r = ns.get(0);
                System.out.println(r_r.name);
            }

        }
        System.out.println("End.");
    }

}
```

**OUTPUT**

```
run:
Right.Right
Right.Right
Right.Right
Right.Right.Update
End.
```