using System.Collections;

using System.Collections.Generic;

using UnityEngine;

using Photon.Pun;

public class PosTriggerSystem : MonoBehaviour

{

    internal int ID; // The ID of this trigger

    public SetDataSystem setdate;

    private void OnTriggerEnter(Collider obj)

    {

        print(gameObject.name + " Says that " + obj.transform.name + " is here !");

        if (obj.GetComponent<PhotonView>().IsMine == true)

        {

            setdate.CheckCurrentPos(ID, obj.name);

        } 

    }

}