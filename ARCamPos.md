using System.Collections;

using System.Collections.Generic;

using UnityEngine;

using UnityEngine.UI;

public class ARCamPos : MonoBehaviour

{

    internal GameObject Player;

    internal Vector3 pos; //current position 

    internal Vector3 Rot; //current rotation 

    public float MovementSpeed;

    internal bool StartPos = false;

    void FixedUpdate()

    {

        if (StartPos == true)

        {

            pos = new Vector3(transform.position.x, -0.3f, transform.position.z);

            Rot = new Vector3(transform.eulerAngles.x, transform.eulerAngles.y, transform.eulerAngles.z);

            Player.transform.eulerAngles = new Vector3(Player.transform.eulerAngles.x, Rot.y, Player.transform.eulerAngles.z);

            Player.transform.position = Vector3.Lerp(Player.transform.position, pos, MovementSpeed);

        }

    }

}

