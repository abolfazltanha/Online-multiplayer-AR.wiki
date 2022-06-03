using System.Collections;

using System.Collections.Generic;

using UnityEngine;

using Photon.Pun;

public class CharacterManager : MonoBehaviour

{

    public GameObject Model; //That mesh we want to show as our character

    public PhotonView photonView;

    internal ARCamPos ARCam;

    private void Start()

    {

        Invoke("Process",3);

    }

    void Process() 

    {

        if (photonView.IsMine == true) 

        {

            ARCam = GameObject.Find("AR Camera").GetComponent<ARCamPos>();

            ARCam.Player = gameObject;

            Model.SetActive(false);

            ARCam.StartPos = true;

        }

        if (photonView.IsMine == false)

        {

            Model.SetActive(true);

        }

            gameObject.name = photonView.Owner.NickName;

    }

}

