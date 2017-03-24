## IFSComparer Tutorial

### How to develop a new similarity measure
Through this tutorial, you will create a new *similarity measure*  that can be used by IFSComparer to perform a comparison process with IFSs representing experience-based evaluations.

The new similarity measure is defined by the following equation:

![Ex01 similarity measure](https://raw.githubusercontent.com/wiki/ifsmetrics-lab/ifsmetrics/images/ex01-sm.png)

To develop this measure with MonoDevelop you can follow these steps:

1. Open the solution file
`IFSMetrics.sln` with [MonoDevelop](http://www.MonoDevelop.com).

2. Right click on `IFSMetrics|IFSComparer|Measures` and select `Add|New File...` (see [Figure 1](images/new-sm-01.png))

3. Choose `General|Empty Class`, write `Ex01SM` in `Name` and click on `New` (see [Figure 2](images/new-sm-02.png)). After this step you will see a basic template of the class `Ex01SM` (see [Figure 3](images/new-sm-03.png)).

4. Replace the content of the class `Ex01SM` with the code

  ```java
  using System;
  using IFSSharedObjects.Models;
  namespace IFSComparer.Measures
  {
    /// <summary>
    ///  This measure was proposed in:
    ///
    ///  IFSMetrics Tutorial: How to code a new similarity measure
    ///
    /// </summary>

    /// Ex01SM is derived from IFSMeasure
    public class Ex01SM:IFSMeasure
    {
      /// <summary>
      /// This is the citation key for this measure.
      /// </summary>
      const String _CITEKEY = "IFSMetricsTut2017";

      /// <summary>
      /// This is the citation for this measure.
      /// </summary>
      const String _CITE = "IFSMetrics, ``A new similarity measure'', IFSMetrics Tutorial";

      /// <summary>
      /// Alpha is a parameter of Ex01SM
      /// </summary>
      double _alpha;
      public double Alpha{
        get { return _alpha;}
        set { _alpha = value; }
      }
      /// <summary>
      /// Beta is a parameter of Ex01SM
      /// </summary>
      double _beta;
      public double Beta{
        get { return _beta;}
        set { _beta = value; }
      }
      /// <summary>
      /// Initializes a new instance of the <see cref="IFSComparer.Measures.Ex01SM"/> class.
      /// </summary>
      public Ex01SM()
      {
        _alpha = 0.5;
        _beta = 0.5;
        base.CiteKey = _CITEKEY;
        base.Cite = _CITE;
      }
      /// <summary>
      /// Initializes a new instance of the <see cref="IFSComparer.Measures.Ex01SM"/> class.
      /// </summary>
      /// <param name="alpha">Alpha.</param>
      /// <param name="beta">Beta.</param>
      public Ex01SM(double alpha, double beta)
      {
        _alpha = alpha;
        _beta = beta;
        base.CiteKey = _CITEKEY;
        base.Cite = _CITE;
      }
      /// <summary>
      /// Computes the similarity between IFSs P and Q.
      /// </summary>
      /// <returns>The computed similarity value.</returns>
      /// <param name="P">IFS P.</param>
      /// <param name="Q">IFS Q.</param>
      public override double GetSimilarity(IFS P, IFS Q)
      {
        double ret =0;            
        double sum = 0;

        int n = Math.Max(P.Count, Q.Count);
        IFSElement q;

        //First, consider the IFSElements in P & Q and P - Q
        foreach (IFSElement p in P.Values)
        {
          if (Q.ContainsKey(p.ElementId)) // P & Q
          {
            q = Q[p.ElementId];
          }
          else //P - Q
          {
            q = new IFSElement();
          }
          sum = sum + _alpha * ((1 + Math.Min (p.Membership, q.Membership)) / (1 + Math.Max (p.Membership, q.Membership)))
            + _beta * ((1 + Math.Min (p.Nonmembership, q.Nonmembership)) / (1 + Math.Max (p.Nonmembership, q.Nonmembership)));
        }

        IFSElement p2;
        //Then, the IFSElements in Q - P
        foreach (IFSElement q2 in Q.Values)
        {
          if (!P.ContainsKey(q2.ElementId))
          {
            p2 = new IFSElement();
            sum = sum + _alpha * ((1 + Math.Min (p2.Membership, q2.Membership)) / (1 + Math.Max (p2.Membership, q2.Membership)))
              + _beta * ((1 + Math.Min (p2.Nonmembership, q2.Nonmembership)) / (1 + Math.Max (p2.Nonmembership, q2.Nonmembership)));
          }

        }
        ret = sum / n;

        return ret;
      }
    }
  }

  ```
5. Open the file `IFSMetrics|IFSComparer|Parameters|SimilarityMeasures.cs` and, after the last `XmlElement`, append a comma and the following code (see [Figure 4](images/new-sm-04.png)).

  ```java
  	XmlElement("Ex01SM", typeof(Ex01SM))  // <--- the new similarity measure
  ```
6. Right click on `IFSMetrics|IFSComparer` and choose `Build IFSComparer`.

At this point you can include the new similarity measure in the experiment-configuration file and run or debug the project

  ```Xml
  <Ex01SM>
    <Code>Ex01-0.4-0..6</Code>
    <Alpha>0.4</Alpha>
    <Beta>0.6</Beta>
  </Ex01SM>

  ```
